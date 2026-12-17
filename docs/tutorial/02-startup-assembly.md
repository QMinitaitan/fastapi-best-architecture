# 第 02 课：启动装配链路——服务如何启动并挂载 URL

> **阅读预计**：6–8 分钟  
> **本课目标**：追踪第 1 条核心链路，看懂 Granian 如何拉起 FastAPI 应用、路由前缀如何层层拼接，以及装配期与运行期 Lifespan 的本质区别。

---

## 课前术语预热

本课会复用第 01 课的 ASGI、中间件、Redis 与连接池，并新引入 4 个启动期关键概念：

| 术语 | 一句话是什么 | 你能直观体会的现象 |
| :--- | :--- | :--- |
| **装配期** | 服务接客前构造 `app` 与挂载路由的阶段 | 代码刚加载时就把所有 URL、中间件装进内存 |
| **Lifespan（生命周期）** | ASGI 规范提供的应用启停钩子 | 启动时自动建表连 Redis，按 `Ctrl+C` 时先清理再退出 |
| **优雅停机** | 停服时排空在途任务并释放连接的机制 | 重启服务不会丢最后几条操作日志，也不会留僵尸连接 |
| **路由前缀（Prefix）** | 给一组子路由统一加上的路径头部 | 升级 `/api/v2` 只改顶层一处，不用挨个改业务接口 |
| **回调注入（依赖解耦）** | 装配期把业务函数传给公共层调用 | `common` 的 JWT 模块不反向依赖 `admin`，架构不缠绕 |

---

## 一、全链路可视化：启动装配图与节点表

服务启动分成**装配期**（组装应用与路由）和**运行期 Lifespan**（初始化资源与优雅停机）两个阶段：

```mermaid
sequenceDiagram
    participant G as Granian（ASGI 入口）
    participant M as main.py
    participant R as registrar.py（装配器）
    participant RT as app/router.py（总路由）
    participant L as Lifespan（生命周期）

    G->>M: 1. 按 main:app 加载 ASGI 应用
    M->>M: 2. 校验必需插件并安装依赖
    M->>R: 3. 调用 register_app()
    R->>RT: 4. 合并插件路由与主路由并挂载
    R-->>G: 返回装配完成的 app 实例
    G->>L: 5. 进入运行期：建表 / 连 Redis / 启日志消费者
    Note over G,L: 服务持续接收 HTTP 请求
    G->>L: 优雅停机：排空日志 / 关 Redis / 释放连接池
```

| 步骤 | 所在阶段 | 做什么 | 核心文件 |
| :--- | :--- | :--- | :--- |
| **1** | ASGI 入口 | 以 `main:app` 启动服务 | `backend/run.py` |
| **2** | 装配前准备 | 检查必需插件并安装依赖 | `backend/main.py` |
| **3** | 应用装配 | 建 FastAPI 实例、挂组件 | `backend/core/registrar.py` |
| **4** | 路由汇聚 | 汇入 `admin` 与 `task` 路由 | `backend/app/router.py` |
| **5** | 运行期 Lifespan | 启动初始化资源、退出释放 | `backend/core/registrar.py` |

---

## 二、核心源码精读（4 个文件，共 49 行）

本课只盯下面 4 个文件里的核心片段，其余 CLI 参数、静态文件与监控配置先跳过。

### 节点 1：ASGI 入口（`backend/run.py`）

```python
    granian.Granian(
        target='main:app',
        interface='asgi',
        ...
    ).serve()
```

- `target='main:app'` 指示 Granian 导入 `main.py` 中的 `app` 对象，`interface='asgi'` 声明按标准 ASGI 协议驱动 FastAPI。

### 节点 2：插件预检与构建入口（`backend/main.py`）

```python
_prepare_plugins()
app = register_app()
```

- 模块被导入时，先执行 `_prepare_plugins()` 校验必需插件并补装依赖，再调用 `register_app()` 进入装配期。

### 节点 3：应用装配与回调注入（`backend/core/registrar.py`）

```python
def register_app() -> FastAPI:
    """注册 FastAPI 应用"""
    app = FastAPI(
        ...
        default_response_class=MsgSpecJSONResponse,
        lifespan=lifespan_manager.build(),
        ...
    )

    register_logger()
    register_security()
    register_socket_app(app)
    register_static_file(app)
    register_middleware(app)
    register_router(app)
    register_page(app)
    register_exception(app)
    register_plugin_hooks(app)
    ...
    return app
```

- `default_response_class=MsgSpecJSONResponse` 指定了第 01 课提到的 `msgspec` 响应编码器；`lifespan=lifespan_manager.build()` 绑定了运行期 Lifespan 钩子。
- 注意区分：`register_security()` **不注册认证中间件**（认证中间件在 `register_middleware(app)` 中装配），它通过**回调注入**让 `common` 层的 JWT 模块能调用 `admin` 的用户查询方法：

```python
def register_security() -> None:
    """注册安全组件，让 JWT 认证从用户体系获取认证用户"""
    from backend.app.admin.service.user_service import user_service
    from backend.common.security.jwt import register_jwt_user_provider

    register_jwt_user_provider(user_service.get_jwt_user)
```

接着看路由如何装进 `app`：

```python
def register_router(app: FastAPI) -> None:
    ...
    dependencies = [Depends(demo_site)] if settings.DEMO_MODE else None

    # API
    router = build_final_router()
    app.include_router(router, dependencies=dependencies)
```

- `build_final_router()` 合并插件路由与项目主路由，再通过 `app.include_router(...)` 挂到应用实例上。

### 节点 4：总路由汇入与路由前缀拼接（`backend/app/router.py`）

```python
from fastapi import APIRouter

from backend.app.admin.api.router import v1 as admin_v1
from backend.app.task.api.router import v1 as task_v1

router = APIRouter()

router.include_router(admin_v1)
router.include_router(task_v1)
```

- 项目主路由把 `admin` 后台与 `task` 异步任务汇入同一总路由，下沉到部门接口时通过**路由前缀**逐级拼出完整 URL：

| 路由层级 | 拼接片段 | 拼出的累计路径 |
| :--- | :--- | :--- |
| `admin` 版本路由 | `/api/v1` | `/api/v1` |
| `sys` 系统分组路由 | `/sys` | `/api/v1/sys` |
| 部门业务路由 | `/depts` | `/api/v1/sys/depts` |

### 节点 5：运行期 Lifespan 与优雅停机（`backend/core/registrar.py`）

装配完成后，Granian 启动事件循环并进入 `register_init`：

```python
@asynccontextmanager
async def register_init(app: FastAPI) -> AsyncGenerator[None, None]:
    ...
    await create_tables()
    await redis_client.init()
    ...
    opera_log_task = asyncio.create_task(OperaLogMiddleware.consumer())

    try:
        yield
    finally:
        await OperaLogMiddleware.stop_consumer(opera_log_task)
        ...
        await redis_client.aclose()
        await dispose_database()
```

- `yield` **之前**完成启动初始化：建表、初始化 Redis、启动操作日志消费者。
- `yield` **之后（`finally` 块）**执行优雅停机：先排空操作日志队列，再关闭 Redis 并释放数据库连接池。
- 细节提示：插件装配期本身也会用独立连接读取 Redis 状态，因此进程可能在进入 Lifespan 前就已经接触过 Redis。

---

## 三、第 02 课工程对接速查

- **装配期 vs 运行期**：`register_app()` 属于装配期，只构造对象和路由表；建表、连 Redis、启日志消费者与释放连接池都在 ASGI Lifespan 运行期完成。
- **优雅停机保障**：停服时 Lifespan 的 `finally` 块按逆序先排空异步日志消费者，再关闭 Redis 和 PostgreSQL 连接池，避免滚动发布丢日志或泄露连接。
- **回调注入解耦**：`register_security()` 在装配期把 `user_service.get_jwt_user` 注入 JWT 模块，避免了公共层反向依赖业务层。

---

## 四、结果预测题

**问题 1：如果有人删掉了 `register_init()` 的 `finally` 块里的 `await dispose_database()`，服务正常接客时会报错吗？重启时有什么隐患？**

<details>
<summary>点我看答案</summary>

正常接客时**不会报错**，因为 `finally` 只在优雅停机阶段触发。  
隐患在于进程退出或频繁滚动发布时，PostgreSQL 连接池没有主动释放，可能残留未及时回收的空闲连接，拖累数据库连接上限。

</details>

**问题 2：如果在系统分组路由文件里漏写了挂载部门路由的那一行，客户端请求 `GET /api/v1/sys/depts` 会发生什么？**

<details>
<summary>点我看答案</summary>

客户端会直接收到 **404 Not Found**，请求完全不会进入部门 API 或 `DeptService`。  
因为装配期路由表里没有登记该前缀路径，在 FastAPI 路由分发阶段就直接结束了。

</details>

---

## 五、动手实证与 Vibe Coding 演练

把下面两段提示词交给 AI 助手，亲手验证路由装配与 Lifespan 优雅停机。

### 实验 A：新增只读诊断接口 + 极简前端状态页

- **实证目的**：亲手验证“装配期按路由前缀挂载新接口 → 运行期响应前端页面”的完整闭环。
- **Vibe Coding 提示词**：

```text
请先新建一个临时练习分支，严格遵循当前仓库 backend/app/admin/api/v1/sys/ 的路由挂载规范：
1. 新增一个极简只读接口 GET /api/v1/sys/status（不改现有接口，返回应用版本、当前环境与服务器时间，使用 response_base.success）。
2. 在仓库外生成一个单文件 HTML 页面 status-card.html，点击按钮请求该接口并用卡片展示返回结果。
3. 告诉我本地启动和验证步骤，验证完我随时可以用 git 还原分支。
```

- **预期现象与结论**：重启服务后 `/docs` 自动出现 `/api/v1/sys/status`，前端状态页点击即可读到 JSON 数据，印证路由前缀拼接与 `register_router()` 装配生效。

### 实验 B：观察 Lifespan 启动与优雅停机顺序

- **实证目的**：通过启停日志亲眼核对 Lifespan 启动初始化与退出释放的逆序关系。
- **Vibe Coding 提示词**：

```text
我想实证 backend/core/registrar.py 中 register_init 的 ASGI Lifespan 执行顺序。
请先帮我在临时分支里，在 register_init 的建表、Redis 初始化、yield 前后，以及 finally 释放资源处加上几条清晰的中文日志标记；
再告诉我如何在本地启动服务，以及按 Ctrl+C 停止后应该在终端里核对哪几行日志。
```

- **预期现象与结论**：启动时依次看到建表、初始化 Redis、启动日志消费者；按 `Ctrl+C` 后严格按逆序看到排空日志队列、关闭 Redis、释放连接池。
