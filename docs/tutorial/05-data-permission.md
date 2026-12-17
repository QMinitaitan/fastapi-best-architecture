# 第 05 课：二级数据权限链路——同一查询为何返回不同数据

> **阅读预计**：7–8 分钟  
> **本课目标**：追踪第 4 条核心链路，以部门树接口（`GET /api/v1/sys/depts`）为例，看懂角色配置的数据范围规则如何被翻译成 SQL 的 `WHERE` 条件，并与第 04 课的一级操作权限形成清晰对照。

---

## 课前术语预热

本课复用 ORM、JWT、RBAC 与路由依赖注入，并新引入 5 个数据安全核心概念：

| 术语 | 一句话是什么 | 你能直观体会的现象 |
| :--- | :--- | :--- |
| **操作权限 vs 数据权限** | 前者管“能不能调接口”，后者管“能查哪几行” | 两人都能调部门树，但看到的数据行数完全不同 |
| **行级数据权限** | 按用户角色动态限制单表可见的数据行范围 | 某角色配了只看指定部门，其余行在查表时直接滤掉 |
| **SQL `WHERE` 条件** | 数据库筛选满足条件记录的过滤子句 | 相当于给查询加上动态筛子，只把允许的行捞出来 |
| **IDOR 越权风险** | 改个 URL 里的 ID 就偷看到别人数据的漏洞 | 仅靠前端隐藏按钮没用，必须在后端查库时强制过滤 |
| **应用层过滤 vs 原生 RLS** | 在 ORM 拼 `WHERE` vs 由数据库内核强制隔离 | FBA 采用应用层过滤，灵活适配动态规则与模板变量 |

---

## 一、全链路可视化：行级过滤时序图与节点表

同样是已认证用户请求 `GET /api/v1/sys/depts`，数据过滤依赖会把角色规则编译成 SQLAlchemy 布尔表达式，一路透传进 ORM 查询：

```mermaid
sequenceDiagram
    participant C as 客户端（已认证）
    participant A as get_dept_tree（API）
    participant F as DataPermissionFilter
    participant S as DeptService.get_tree
    participant D as CRUDDept.get_all
    participant PG as PostgreSQL

    C->>A: 1. GET /api/v1/sys/depts
    A->>F: 2. 路由依赖执行 DataPermissionFilter(Dept)
    F->>F: 读取 request.user 角色范围与规则，编译 SQL 条件
    F-->>A: 注入 data_filter（ColumnElement）
    A->>S: 3. 透传 data_filter 与查询参数
    S->>D: 4. 传入 select_models_order()
    D->>PG: SELECT sys_dept WHERE deleted=0 AND <data_filter>
    PG-->>S: 返回被过滤后的部门行
    S->>S: 5. get_tree_data() 拼装部门树
    S-->>C: 返回当前用户可见的部门树
```

| 步骤 | 所在层 | 做什么 | 核心文件 |
| :--- | :--- | :--- | :--- |
| **1** | API 入口 | 声明 `DataPermissionFilter(Dept)` | `backend/app/admin/api/v1/sys/dept.py` |
| **2** | 数据过滤依赖 | 将角色数据规则编译为 SQL 条件 | `backend/common/security/permission.py` |
| **3** | Service 层 | 原样透传 `data_filter` 并拼树 | `backend/app/admin/service/dept_service.py` |
| **4** | CRUD 层 | 将 `data_filter` 拼入 ORM 查询 | `backend/app/admin/crud/crud_dept.py` |
| **5** | 数据库执行 | 按 `WHERE` 条件筛选可见记录行 | PostgreSQL `sys_dept` |

---

## 二、核心源码精读（4 个文件，共 49 行）

本课聚焦“角色规则怎么变成 `WHERE` 条件并落到查询里”，先跳过树递归算法和规则管理后台接口。

### 节点 1：在路由上声明模型过滤器（`backend/app/admin/api/v1/sys/dept.py`）

```python
@router.get('', summary='获取部门树', dependencies=[DependsJwtAuth])
async def get_dept_tree(
    db: CurrentSession,
    data_filter: Annotated[ColumnElement[bool], Depends(DataPermissionFilter(Dept))],
    query: Annotated[DeptQueryParam, Query()],
) -> ResponseSchemaModel[list[GetDeptTree]]:
    dept = await dept_service.get_tree(
        db=db,
        data_filter=data_filter,
        name=query.name,
        leader=query.leader,
        phone=query.phone,
        status=query.status,
    )
    return response_base.success(data=dept)
```

- 和第 04 课对比：创建部门挂 `DependsRBAC` 管操作权限，部门树查询通过 `Depends(DataPermissionFilter(Dept))` 注入 `data_filter` 管数据范围。
- 这里的 `data_filter` 不是字符串，而是 SQLAlchemy 的布尔条件表达式（`ColumnElement[bool]`），天然防 SQL 注入。

### 节点 2：编译角色规则与四类边界分支（`backend/common/security/permission.py`）

先看过滤器入口如何调用核心编译函数：

```python
class DataPermissionFilter:
    ...
    async def __call__(self, request: Request) -> ColumnElement[bool]:
        model_map = await run_in_threadpool(get_data_permission_models) if not self.models else None
        return filter_data_permission(request, *self.models, _model_map=model_map)
```

再看 `filter_data_permission()` 里最关键的 **4 类边界分支**：

```python
    # 超级管理员不过滤
    if request.user.is_superuser:
        return or_(1 == 1)

    # 角色未启用数据权限过滤
    for role in request.user.roles:
        if role.status and not role.is_filter_scopes:
            return or_(1 == 1)

    # 获取数据规则
    data_rules = set()
    for role in request.user.roles:
        if not role.status:
            continue
        for scope in role.scopes:
            if scope.status:
                data_rules.update(rule for rule in scope.rules if rule is not None)

    # 启用数据权限过滤，但没有已启用的数据权限
    if not data_rules:
        return or_(1 != 1)
    ...
    # 组合所有条件
    where_list = []
    if where_and_list:
        where_list.append(and_(*where_and_list))
    if where_or_list:
        where_list.append(or_(*where_or_list))

    return or_(*where_list) if where_list else or_(1 == 1)
```

注意理解系统**并没有写死“主管只能看本部门”**，一切行为都来自角色配置的数据范围（`scopes`）与规则（`rules`），四个边界务必分清：

| 账号 / 角色状态 | 生成的 SQL 条件 | 实际查询效果 |
| :--- | :--- | :--- |
| **超级管理员** | `1 = 1`（恒真） | 不做行过滤，查看全部 |
| **任一启用角色未开过滤** | `1 = 1`（恒真） | 不做行过滤，查看全部 |
| **开启过滤但无启用规则** | `1 != 1`（恒假） | 返回空列表，一条都看不到 |
| **有规则但对目标表全未命中** | 末尾回退 `1 = 1` | 不会误拦无关模型的查询 |

### 节点 3：Service 原样透传并组装树（`backend/app/admin/service/dept_service.py`）

```python
        dept_select = await dept_dao.get_all(db, data_filter, name, leader, phone, status)
        tree_data = get_tree_data(dept_select)
        return tree_data
```

- Service 不解析也不拼接过滤条件，原样把 `data_filter` 交给 CRUD，等查回允许的行后再用 `get_tree_data()` 组装成树。

### 节点 4：CRUD 合并软删除与数据过滤条件（`backend/app/admin/crud/crud_dept.py`）

```python
        filters = {'deleted': 0}
        ...
        return await self.select_models_order(db, 'sort', 'asc', data_filter, **filters)
```

- `data_filter` 与 `deleted=0` 及用户筛选参数一起进入最终 `SELECT ... WHERE ...` 查询，确保越权行在数据库阶段就被过滤掉，绝不先全表查进内存再删减。

---

## 三、第 05 课工程对接速查

- **两级权限分工**：`DependsRBAC` 决定“能不能执行这个接口”，`DataPermissionFilter(Model)` 决定“查表时能捞出哪几行”，接口按需组合声明。
- **规则驱动而非写死**：数据范围不是硬编码在 `DeptService` 里的，而是通过角色的 `scopes` 和 `rules`（支持 `${user_id}`、`${dept_id}` 等模板变量）动态编译为 SQLAlchemy 表达式。
- **应用层过滤边界**：开启过滤但一条有效规则都没配会返回 `1 != 1`（全空）；但若配置了其他表的规则而未命中当前模型，末尾会回退为 `1 == 1`，评审敏感表规则时需留意覆盖范围。
- **防 IDOR 越权习惯**：改造自己项目时，不仅列表接口要挂 `DataPermissionFilter`，详情/修改接口也要按需校验目标记录归属，避免猜 ID 越权读取。

---

## 四、结果预测题

**问题 1：某普通账号所属角色开启了数据权限过滤（`is_filter_scopes=True`），但管理员忘了给这个角色绑定任何已启用的数据规则。调用 `GET /api/v1/sys/depts` 会返回全公司部门，还是空列表？**

<details>
<summary>点我看答案</summary>

会返回**空列表**。  
因为 `data_rules` 为空时，`filter_data_permission` 直接返回恒假条件 `or_(1 != 1)`，数据库查不出任何行。

</details>

**问题 2：某账号同时拥有两个启用角色——角色 A 开启了数据权限过滤（只看部门 12），角色 B 关闭了数据权限过滤（`is_filter_scopes=False`）。调用部门树接口时，他能看到全公司还是只看到部门 12？**

<details>
<summary>点我看答案</summary>

能看到**全公司部门**。  
源码里只要遍历到任一启用且 `not role.is_filter_scopes` 的角色，就会提前 `return or_(1 == 1)` 放行，采取的是多角色权限取并集（宽松优先）策略。

</details>

---

## 五、动手实证与 Vibe Coding 演练

用下面两个演练亲手看到“同一接口、不同账号返回不同数据行”以及底层生成的真实 `WHERE` 条件。

### 实验 A：双账号部门树过滤对比页

- **实证目的**：用极简前端并排对比超级管理员与受限角色调用同一 `GET /api/v1/sys/depts` 接口的返回差异。
- **Vibe Coding 提示词**：

```text
请帮我在仓库外生成一个单文件 HTML 页面 data-scope-compare.html（不改后端源码）：
1. 页面左右两栏分别输入账号 A（如超管）和账号 B（配置了限定部门 ID 规则的角色）的 Bearer Token。
2. 点击顶部“同时查询部门树”按钮，用两个 Token 并行请求 GET /api/v1/sys/depts。
3. 左右并排展示各自返回的部门数量、部门 ID 列表和树形缩进预览，直观高亮差异。
```

- **预期现象与结论**：两个账号请求完全相同的 URL，左侧返回全部门树，右侧只出现规则放行的那几条部门记录，直观验证二级行级过滤生效。

### 实验 B：打印真实编译出的 SQL `WHERE` 条件

- **实证目的**：亲眼看到 `DataPermissionFilter(Dept)` 把角色规则翻译成什么 SQL 表达式，消除“黑盒魔法”感。
- **Vibe Coding 提示词**：

```text
我想实证 FBA 的应用层行级过滤到底生成了什么 SQL WHERE 语句。
请告诉我如何在本地开启 SQLAlchemy SQL 日志（或帮我写一个仓库外只读调试小脚本，构造模拟的 superuser / 无规则角色 / 指定 dept_id 规则，调用 filter_data_permission 并 compile 出带参数的 PostgreSQL WHERE 字符串打印出来），不要改动项目源码。
```

- **预期现象与结论**：终端会清晰打印出 `1 = 1`、`1 != 1` 以及 `sys_dept.id = 12` 等真实 SQL 片段，彻底看懂 ORM 是如何安全地把业务规则注入数据库查询的。
