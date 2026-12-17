# 第 04 课：认证与一级权限链路——谁能发起“新建部门”

> **阅读预计**：7–8 分钟  
> **本课目标**：追踪第 3 条核心链路，沿着同一个 `POST /api/v1/sys/depts` 请求，彻底分清“认证（你是谁）”和“鉴权（你能不能干）”，看清无权限请求是在进入业务前哪一步被拦下的。

---

## 课前术语预热

本课会复用前面学过的 JWT、RBAC、中间件、Redis 与回调注入，并引入 5 个安全门禁核心概念：

| 术语 | 一句话是什么 | 你能直观体会的现象 |
| :--- | :--- | :--- |
| **Bearer Token** | 放在 `Authorization` 请求头里的令牌格式 | 请求头写 `Bearer eyJ...`，后端就能提取 JWT |
| **认证（Authentication）** | 核实调用者真实身份（你是谁） | 没带或令牌过期时，直接返回 `401` 要求重登 |
| **鉴权（Authorization）** | 核实已登录用户能否执行当前操作 | 已登录但没按钮权限时，返回 `403` 拒绝访问 |
| **会话吊销** | 服务端主动让未过期的 JWT 立刻作废 | 改密码或踢人下线时删掉 Redis 键，旧令牌秒失效 |
| **路由依赖注入** | 执行接口函数前按顺序跑完的前置检查 | `RequestPermission` 先记下标识，`DependsRBAC` 再核对 |

---

## 一、全链路可视化：认证与鉴权时序图与节点表

一次受保护的写请求，必须连续通过**中间件认证**与**路由依赖鉴权**两道关卡，才会真正进入 `create_dept`：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant MW as JwtAuthMiddleware
    participant JWT as jwt_authentication
    participant RED as Redis + 用户提供者
    participant DEP as 路由依赖（权限标识 + RBAC）
    participant API as create_dept

    C->>MW: 1. 携带 Bearer Token 请求 POST /api/v1/sys/depts
    MW->>JWT: 2. 提取令牌并解析签名
    JWT->>RED: 比对 Redis 会话 + 回调加载用户
    alt 令牌无效或 Redis 会话已吊销
        JWT-->>MW: 抛出 TokenError（401）
        MW-->>C: 返回 401 未认证（或交依赖拦截）
    else 认证通过（写入 request.user）
        MW->>DEP: 3. RequestPermission 写入 sys:dept:add
        DEP->>DEP: 4. rbac_verify 核对角色、is_staff 与菜单权限
        alt 无操作权限
            DEP-->>C: 抛出 AuthorizationError（403）
        else 鉴权通过
            DEP->>API: 5. 放行进入 create_dept 执行业务
        end
    end
```

| 步骤 | 所在层 | 做什么 | 核心文件 |
| :--- | :--- | :--- | :--- |
| **1** | 认证中间件 | 提取请求头 Bearer Token | `backend/middleware/jwt_auth_middleware.py` |
| **2** | JWT 校验层 | 验签、比对 Redis、加载用户 | `backend/common/security/jwt.py` |
| **3** | 路由权限声明 | 声明接口需 `sys:dept:add` | `backend/app/admin/api/v1/sys/dept.py` |
| **4** | 上下文标记 | 把权限标识写入请求上下文 | `backend/common/security/permission.py` |
| **5** | RBAC 鉴权层 | 核对角色状态与菜单权限集合 | `backend/common/security/rbac.py` |

---

## 二、核心源码精读（5 个文件，共 53 行）

本课聚焦“请求进入接口前如何做认证与一级鉴权”，先跳过登录签发、令牌刷新和 Casbin 模式。

### 节点 1：提取 Bearer Token（`backend/middleware/jwt_auth_middleware.py`）

```python
    async def authenticate(self, request: Request) -> tuple[AuthCredentials, GetUserInfoWithRelationDetail] | None:
        token = self.extract_token(request)
        if token is None:
            return None

        try:
            user = await jwt_authentication(token)
        except TokenError as exc:
            if settings.TOKEN_REQUEST_UNDERLYING_SECURITY:
                raise AuthenticationError(code=exc.code, msg=exc.detail, headers=exc.headers)
            ctx.__request_jwt_authentication_exception__ = exc
            return None
        ...
        return AuthCredentials(['authenticated']), user
```

- 中间件对所有请求统一尝试提取 Bearer Token；未携带令牌时先返回 `None`，让公开接口继续放行，受保护接口则由后续路由依赖拦截。
- 认证成功后把用户对象挂到 `request.user` 上，后续所有路由依赖和业务函数都能直接读取当前身份。

### 节点 2：Redis 会话比对与用户加载（`backend/common/security/jwt.py`）

```python
async def jwt_authentication(token: str) -> JwtUser:
    token_payload = jwt_decode(token)
    ctx.user_id = token_payload.user_id
    redis_token = await redis_client.get(f'{settings.TOKEN_REDIS_PREFIX}:{ctx.user_id}:{token_payload.session_uuid}')
    if not redis_token:
        raise errors.TokenError(msg='Token 已过期')
    if token != redis_token:
        raise errors.TokenError(msg='Token 已失效')
    if _jwt_user_provider is None:
        raise RuntimeError('JWT 用户提供者未注册，请在应用启动时调用 register_jwt_user_provider')

    user = await _jwt_user_provider(user_id=ctx.user_id)
```

- 纯无状态 JWT 有一个经典痛点：签发后无法提前作废。FBA 通过把有效令牌同步存入 Redis 解决了**会话吊销**问题——只要踢下线或改密码清掉 Redis 键，旧令牌立刻失效。
- `_jwt_user_provider` 正是第 02 课在 `register_security()` 里通过回调注入的 `user_service.get_jwt_user`。

### 节点 3：接口声明权限标识与 RBAC 依赖（`backend/app/admin/api/v1/sys/dept.py`）

```python
@router.post(
    '',
    summary='创建部门',
    dependencies=[
        Depends(RequestPermission('sys:dept:add')),
        DependsRBAC,
    ],
)
async def create_dept(db: CurrentSessionTransaction, obj: CreateDeptParam) -> ResponseModel:
    await dept_service.create(db=db, obj=obj)
    return response_base.success()
```

- FastAPI 按列表正序执行路由依赖：`RequestPermission('sys:dept:add')` 必须排在 `DependsRBAC` 前面，先登记标识再做校验。
- 注意并非所有接口都挂 `DependsRBAC`——像第 03 课的部门详情接口只挂了 `DependsJwtAuth`，说明只要求登录认证、不卡菜单按钮权限。

### 节点 4：将权限标识写入请求上下文（`backend/common/security/permission.py`）

```python
    async def __call__(self, request: Request) -> None:
        if settings.RBAC_ROLE_MENU_MODE:
            if not isinstance(self.value, str):
                raise errors.ServerError

            # 设置权限标识到上下文
            ctx.permission = self.value
```

- 在默认角色菜单模式下，这一步只做一件极轻量的事：把 `'sys:dept:add'` 存进当前请求上下文 `ctx.permission`。

### 节点 5：RBAC 逐级放行与拦截（`backend/common/security/rbac.py`）

```python
async def rbac_verify(request: Request, _token: CurrentToken) -> None:  # ruff:ignore[complex-structure]
    ...
    if request.user.is_superuser:
        return
    ...
    enabled_roles = [role for role in user_roles if role.status == StatusType.enable]
    if not enabled_roles:
        raise errors.AuthorizationError(msg=t('error.token.role_locked'))
    ...
    method = request.method
    if method not in {MethodType.GET, MethodType.OPTIONS} and not request.user.is_staff:
        raise errors.AuthorizationError(msg=t('error.rbac.staff_forbidden'))
    if settings.RBAC_ROLE_MENU_MODE:
        path_auth_perm = ctx.permission
        ...
        if path_auth_perm not in allow_perms:
            raise errors.AuthorizationError
```

- 参数 `_token: CurrentToken` 先强制确认 JWT 认证已成立；超级管理员直接旁路放行。
- 普通账号必须依次通过三关：**存在启用角色** → **写操作要求 `is_staff=True`** → **启用菜单的权限集合包含 `sys:dept:add`**。任何一关失败即抛 `AuthorizationError`（403），`create_dept` 与数据库写事务压根不会启动。

---

## 三、第 04 课工程对接速查

- **认证与鉴权分离**：`JwtAuthMiddleware` + `jwt_authentication` 解决“你是谁”（401），`RequestPermission` + `DependsRBAC` 解决“能不能点这个接口”（403）。
- **JWT + Redis 双重保障**：JWT 负责自包含验签，Redis 保存活跃会话实现即时吊销与强制下线；受保护请求都会有一次轻量 Redis 读开销。
- **依赖顺序约束**：路由上 `RequestPermission('xxx')` 必须写在 `DependsRBAC` 之前，否则鉴权时上下文里读不到权限标识。
- **按接口精细声明**：公开接口不加依赖，仅需登录的读接口挂 `DependsJwtAuth`，敏感操作再挂 `RequestPermission` + `DependsRBAC`。

---

## 四、结果预测题

**问题 1：一个普通员工账号已成功登录，但他的角色没有分配 `sys:dept:add` 菜单权限。当他直接调用 `POST /api/v1/sys/depts` 时，会收到 401 还是 403？`DeptService.create` 会运行吗？**

<details>
<summary>点我看答案</summary>

会收到 **403（`AuthorizationError`）**，`DeptService.create` **完全不会运行**。  
因为他的 Bearer Token 有效，能通过 JWT 认证（不是 401），但在 `rbac_verify` 核对菜单权限集合时被直接拦下，业务函数与写事务都不会启动。

</details>

**问题 2：某账号的 `is_staff` 为 `False`，即使角色勾上了 `sys:dept:add`，调用 `POST /api/v1/sys/depts` 能成功吗？**

<details>
<summary>点我看答案</summary>

**不能成功。**  
在 `rbac_verify` 里，非 `GET`/`OPTIONS` 的后台写请求会先检查 `request.user.is_staff`，为 `False` 时直接抛出 `AuthorizationError`（403）。

</details>

---

## 五、动手实证与 Vibe Coding 演练

用下面两个演练亲手验证 401、403、200 三种门禁状态和 Redis 会话吊销。

### 实验 A：多角色 Token 切换测试面板（实证 401 / 403 / 200）

- **实证目的**：用极简前端一键切换“无 Token / 普通无权限账号 / 管理员账号”调用同一新建接口，直观区分认证失败与鉴权失败。
- **Vibe Coding 提示词**：

```text
请帮我在仓库外生成一个单文件 HTML 测试面板 auth-rbac-lab.html（不改后端源码）：
1. 支持填入 3 组配置：未登录（空 Token）、普通角色 Token、超级管理员 Token，一键切换当前使用的身份。
2. 点击“测试新建部门”按钮，向 POST /api/v1/sys/depts 发送合法请求体。
3. 页面用不同颜色徽章醒目展示 HTTP 状态码（401 未认证 / 403 无权限 / 200 放行）和后端返回消息。
```

- **预期现象与结论**：空 Token 或篡改 Token 触发 401，普通无权限角色触发 403，超级管理员返回 200，清晰验证两道门禁各自负责什么。

### 实验 B：Redis 会话吊销实证（实证旧 Token 秒级失效）

- **实证目的**：验证删除 Redis 中的会话键或退出登录后，尚未到达过期时间的旧 JWT 是否会立刻被拦截。
- **Vibe Coding 提示词**：

```text
请帮我在仓库外写一个极简 Python 验证脚本 test_token_revoke.py（使用 httpx，不改项目源码）：
1. 接收一个有效 Bearer Token，先调用一次 GET /api/v1/sys/depts 确认返回 200。
2. 暂停等待我手动退出登录（或用 redis-cli 删除对应 fba:token:* 键）后按回车继续。
3. 使用同一个旧 Token 再次请求同一接口，打印状态码和错误提示。
```

- **预期现象与结论**：第一次请求成功返回 200，删掉 Redis 会话键后同一个未过期 JWT 立刻被 `jwt_authentication` 拦下并提示 Token 已过期/失效。
