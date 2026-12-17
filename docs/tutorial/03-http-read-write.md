# 第 03 课：HTTP 业务读写链路——部门模块如何走通五层与事务

> **阅读预计**：7–9 分钟  
> **本课目标**：追踪第 2 条核心链路，以部门新建（`POST /api/v1/sys/depts`）和详情查询（`GET /api/v1/sys/depts/{pk}`）为例，看透单向分层、Schema 契约、逻辑删除约束与数据库事务边界。

> **前置说明**：两条接口均需先通过 JWT 认证（写接口还需 RBAC 权限校验），门禁细节放在第 04 课拆解，本课默认调用者已获授权。

---

## 课前术语预热

本课复用前面学过的 ORM、Schema、Model 与路由前缀，并新引入 5 个数据库与事务核心概念：

| 术语 | 一句话是什么 | 你能直观体会的现象 |
| :--- | :--- | :--- |
| **数据库事务（Transaction）** | 把多步数据库读写打包成一个整体 | 要么全成功落盘，要么全撤销，绝不留半成品 |
| **原子性与回滚（Rollback）** | 中途任何一步报错即撤销已做的改动 | 写了一半突然抛异常，刷新表发现没留任何脏行 |
| **逻辑删除（软删除）** | 不删真实数据行，只改状态标记列 | 历史数据仍可审计追溯，常规列表却再也查不到它 |
| **复合唯一约束** | 由多个列联合构成的数据库唯一规则 | 既能拦住活跃部门重名，又允许删掉后重建同名部门 |
| **逻辑外键** | 只建普通索引、在应用层校验关联关系 | 高并发写表不争锁，错填父 ID 时返回友好业务提示 |

---

## 一、全链路可视化：写操作时序图与节点表

以“新建一个部门”为例，看请求如何穿过五层并由数据库事务兜底：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as API + Schema
    participant TX as 事务会话（db.py）
    participant S as DeptService
    participant D as CRUD + Model
    participant PG as PostgreSQL

    C->>A: 1. POST /api/v1/sys/depts
    A->>A: Pydantic 按 CreateDeptParam 校验字段
    A->>TX: 2. 注入 CurrentSessionTransaction（开启事务）
    A->>S: 3. 调用 DeptService.create()
    S->>D: 查重名 / 查父部门是否存在
    D->>PG: SELECT sys_dept（deleted=0）
    alt 校验通过
        S->>D: 4. 调用 dept_dao.create()
        D->>PG: INSERT INTO sys_dept
        S-->>A: 正常返回
        TX->>PG: 5. 事务自动 COMMIT
        A-->>C: 返回成功响应
    else 重名或父部门不存在
        S-->>TX: 抛出业务异常
        TX->>PG: 5. 事务自动 ROLLBACK
        A-->>C: 统一异常处理器返回错误响应
    end
```

| 步骤 | 所在层 | 做什么 | 核心文件 |
| :--- | :--- | :--- | :--- |
| **1** | API + Schema | 接请求、校验参数与格式 | `backend/app/admin/api/v1/sys/dept.py` |
| **2** | 事务会话层 | 为写接口开启数据库事务 | `backend/database/db.py` |
| **3** | Service 业务层 | 判重名、校验父部门存在 | `backend/app/admin/service/dept_service.py` |
| **4** | CRUD + Model | 按 ORM 映射执行读写 SQL | `backend/app/admin/crud/crud_dept.py` |
| **5** | 数据库提交 | 正常提交、异常自动回滚 | `backend/database/db.py` |

---

## 二、核心源码精读（5 个文件，共 50 行）

本课只读部门“新建 + 详情查询”这两条最短路径，先跳过树形拼装和改删逻辑。

### 节点 1：API 入口与 Schema 契约（`backend/app/admin/api/v1/sys/dept.py`）

```python
@router.get('/{pk}', summary='获取部门详情', dependencies=[DependsJwtAuth])
async def get_dept(
    db: CurrentSession, pk: Annotated[int, Path(description='部门 ID')]
) -> ResponseSchemaModel[GetDeptDetail]:
    data = await dept_service.get(db=db, pk=pk)
    return response_base.success(data=data)
```

```python
async def create_dept(db: CurrentSessionTransaction, obj: CreateDeptParam) -> ResponseModel:
    await dept_service.create(db=db, obj=obj)
    return response_base.success()
```

- API 层极薄：只声明入参/出参契约、转发给 `dept_service`、包装统一响应，不夹杂任何业务判断。
- 注意会话注入差异：**读接口**用 `CurrentSession`，**写接口**用带数据库事务的 `CurrentSessionTransaction`。
- 入参 `CreateDeptParam` 在进入函数前自动由 Pydantic 校验，核心字段如下：

| 字段名 | 类型与必填 | 作用说明 |
| :--- | :--- | :--- |
| `name` | `str`（必填） | 部门名称 |
| `status` | `StatusType`（必填） | 部门状态（启用 / 停用） |
| `parent_id` | `int \| None`（可选） | 上级部门 ID |
| `sort` | `int`（默认 0） | 排序权重（必须 >= 0） |

### 节点 2：Service 业务规则（`backend/app/admin/service/dept_service.py`）

```python
    async def get(*, db: AsyncSession, pk: int) -> Dept:
        ...
        dept = await dept_dao.get(db, pk)
        if not dept:
            raise errors.NotFoundError(msg=t('error.dept.not_found'))
        return dept
```

```python
    async def create(*, db: AsyncSession, obj: CreateDeptParam) -> None:
        ...
        dept = await dept_dao.get_by_name(db, obj.name)
        if dept:
            raise errors.ConflictError(msg=t('error.dept.name_exists'))
        if obj.parent_id is not None:
            parent_dept = await dept_dao.get(db, obj.parent_id)
            if not parent_dept:
                raise errors.NotFoundError(msg=t('error.dept.parent_not_found'))
        await dept_dao.create(db, obj)
```

- 所有业务决策集中在 Service：先查重名，再确认逻辑外键 `parent_id` 对应的父部门存在，最后才放行写入。
- 规则不满足时直接抛出语义化业务异常（`ConflictError` / `NotFoundError`），交由全局异常处理器转为标准 HTTP 错误响应。

### 节点 3：CRUD 数据存取（`backend/app/admin/crud/crud_dept.py`）

```python
class CRUDDept(CRUDPlus[Dept]):
    async def get(self, db: AsyncSession, dept_id: int) -> Dept | None:
        return await self.select_model_by_column(db, id=dept_id, deleted=0)

    async def get_by_name(self, db: AsyncSession, name: str) -> Dept | None:
        return await self.select_model_by_column(db, name=name, deleted=0)

    async def create(self, db: AsyncSession, obj: CreateDeptParam) -> None:
        await self.create_model(db, obj)


dept_dao: CRUDDept = CRUDDept(Dept)
```

- `CRUDDept` 继承泛型基类 `CRUDPlus[Dept]`，`dept_dao` 绑定 `Dept` 模型复用标准单表读写。
- `get` 与 `get_by_name` 均固定附带 `deleted=0`，确保所有常规查询自动屏蔽逻辑删除的记录。

### 节点 4：Model 表结构与约束（`backend/app/admin/model/dept.py`）

```python
class Dept(Base):
    __tablename__ = 'sys_dept'
    __table_args__ = (
        sa.UniqueConstraint('name', 'deleted', name='uk_sys_dept_name_deleted'),
        {'comment': '部门表'},
    )
    ...
    name: Mapped[str] = mapped_column(sa.String(64), comment='部门名称')
    ...
    # 父级部门
    parent_id: Mapped[int | None] = mapped_column(sa.BigInteger, default=None, index=True, comment='父部门ID')
```

- **逻辑删除 + 复合唯一约束**：活跃行 `deleted=0`，删除时 `deleted` 改写为主键 `id`。搭配 `(name, deleted)` 复合唯一约束，既能在数据库层兜底拦截活跃部门重名，又允许“删掉旧部门后重建同名部门”。
- **逻辑外键**：`parent_id` 只建了普通索引，不加数据库物理外键，降低写入锁竞争并方便后续迁移分表。

### 节点 5：数据库事务边界（`backend/database/db.py`）

```python
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """获取默认数据源会话"""
    async with async_db_session() as session:
        yield session


async def get_db_transaction() -> AsyncGenerator[AsyncSession, None]:
    """获取默认数据源事务会话"""
    async with async_db_session.begin() as session:
        yield session
...
type CurrentSession = Annotated[AsyncSession, Depends(get_db)]
type CurrentSessionTransaction = Annotated[AsyncSession, Depends(get_db_transaction, scope='function')]
```

- `CurrentSessionTransaction` 通过 `async_db_session.begin()` 为写接口提供原子性保护：正常退出自动 `COMMIT`，任何异常自动 `ROLLBACK`。
- `scope='function'` 确保事务提交在**API 函数返回后、HTTP 响应发出前**完成，彻底杜绝“前端收到成功提示、数据库提交却意外失败”的假成功问题。

---

## 三、第 03 课工程对接速查

- **读写会话分离**：纯查询用 `CurrentSession`，写操作用 `CurrentSessionTransaction`，减少无意义的事务开销。
- **提交时机保障**：写事务由依赖注入统一托管并指定 `scope='function'`，确保真正 `COMMIT` 落盘后再发回 HTTP 响应。
- **双保险防重名**：Service 层先查重给出友好业务提示，数据库层再靠 `(name, deleted)` 复合唯一约束兜底高并发竞态写入。
- **逻辑外键与软删除**：`parent_id` 用带索引的逻辑外键，删除用 `deleted = id` 软删除方案，兼顾审计留痕与同名重建。

---

## 四、结果预测题

**问题 1：提交已存在的部门名“财务部”，代码会在哪一层中断？事务如何收尾，表里会留脏数据吗？**

<details>
<summary>点我看答案</summary>

在 **Service 层**（`DeptService.create` 查重）抛出 `ConflictError` 立即中断，不会执行到 `dept_dao.create`。  
异常冒泡触发 `CurrentSessionTransaction` 自动 `ROLLBACK`，全局异常处理器返回错误响应，数据库不留任何脏数据。

</details>

**问题 2：新建部门时填了不存在的 `parent_id=9999`，为什么不是 PostgreSQL 报外键错，而是返回清晰的“父部门不存在”？**

<details>
<summary>点我看答案</summary>

因为 `parent_id` 采用的是**逻辑外键**（只建索引、不加物理外键），有效性由 `DeptService.create` 主动查表并抛出 `NotFoundError`，把错误控制在应用层。

</details>

**问题 3：部门 `id=12` 已被删除，但数据库里明明还有这行记录，请求 `GET /api/v1/sys/depts/12` 会返回它吗？**

<details>
<summary>点我看答案</summary>

**不会返回。**  
逻辑删除已把该行 `deleted` 改为 `12`，而 `CRUDDept.get` 固定带 `deleted=0` 过滤条件，查不到后 `DeptService.get` 抛出 `NotFoundError`。

</details>

---

## 五、动手实证与 Vibe Coding 演练

读写链路最怕“只看懂概念，没见过真实回滚和并发冲突”。用下面两个演练亲手试出来。

### 实验 A：极简前端“部门录入卡”（实证正常落库 vs 异常自动回滚）

- **实证目的**：用极简表单分别提交正常部门、重名部门与非法父部门 ID，直观对比事务提交与自动回滚。
- **Vibe Coding 提示词**：

```text
请帮我在仓库外生成一个单文件 HTML 页面 dept-card.html（不改动后端源码）：
1. 顶部输入本地后端地址（默认 http://127.0.0.1:8000）和登录后的 Bearer Token。
2. 左侧是一个“新建部门”表单（name、parent_id、status），提交调用 POST /api/v1/sys/depts，并高亮展示返回的状态码与完整 JSON。
3. 右侧提供“刷新部门树”按钮，调用 GET /api/v1/sys/depts 展示当前真实入库的部门列表。
```

- **预期现象与结论**：提交新名称后刷新列表立即可见（`COMMIT` 生效）；再次提交同名部门或不存在的 `parent_id` 时页面立刻弹出业务错误，刷新列表没有任何残余脏数据（`ROLLBACK` 生效）。

### 实验 B：高并发重名竞态实证（实证双保险兜底）

- **实证目的**：同一瞬间并发发出 10 个同名部门创建请求，亲眼验证 Service 查重与 `(name, deleted)` 复合唯一约束如何联手防脏数据。
- **Vibe Coding 提示词**：

```text
请帮我在仓库外写一个独立的 Python 异步脚本 test_dept_race.py（使用 asyncio + httpx，不改项目源码）。
脚本接收 Bearer Token 和一个全新的测试部门名，利用 asyncio.gather 在同一瞬间并发发送 10 个相同的 POST /api/v1/sys/depts 请求。
最后汇总打印每个请求的 HTTP 状态码与返回消息，并再查一次部门列表，核对数据库中该名称最终到底落库了几条。
```

- **预期现象与结论**：10 个并发请求中只会有 **1 个成功**，其余 9 个全部被拒绝（部分被 Service 重名检查拦截，极窄并发窗口下由 PostgreSQL 复合唯一约束兜底触发回滚），数据库最终只存在 1 条有效记录。
