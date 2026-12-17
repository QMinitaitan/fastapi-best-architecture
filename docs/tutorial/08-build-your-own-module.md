# 第 08 课：实战演练——把 FBA 改造成你自己的项目

> **阅读预计**：7–9 分钟  
> **本课目标**：把前 7 课吃透的架构、分层与 6 条链路，沉淀成一套可直接落地的 **5 步标准改造法** 与 **Vibe Coding 提示词套件**，带你亲手新增属于自己的业务模块，同时保留日后同步上游更新的能力。

---

## 课前术语预热

进入动手改造阶段，先统一 4 个工程交付常用词：

| 术语 | 一句话是什么 | 你能直观体会的现象 |
| :--- | :--- | :--- |
| **领域建模** | 先想清核心实体、字段与唯一约束再写代码 | 先定“项目表有哪些列、什么不能重复”，返工少一半 |
| **API 契约优先** | 先约定 URL、入参 Schema 与出参格式 | 前后端和 AI 按同一份契约并行开发，联调一次过 |
| **回归验证** | 改完代码后复测权限、回滚与并发边界 | 确保新加接口没破坏登录拦截，也不会高并发写脏数据 |
| **灰度改造策略** | 不乱改框架底座，只通过新模块或插件扩展 | 以后 FBA 官方发新版，`git merge` 几乎零冲突 |

---

## 一、把 FBA 改成自己项目的 5 步标准改造法

无论你要做知识库、AI 助手后台、工单系统还是资产管理，落地一个新业务永远遵循同一条标准流水线：

```mermaid
flowchart LR
    S1["1. 领域建模（Model）"] --> S2["2. 定义契约（Schema）"]
    S2 --> S3["3. 存取与规则（CRUD + Service）"]
    S3 --> S4["4. 挂路由与两级权限（API）"]
    S4 --> S5["5. 前端联调与压测验收"]
```

| 步骤 | 做什么 | 核心检查点 | 参照范本 |
| :--- | :--- | :--- | :--- |
| **1. 定表模型** | 建 ORM `Model`、加索引与软删除约束 | 逻辑外键加 `index=True`，防重加复合唯一约束 | `admin/model/dept.py` |
| **2. 定契约** | 写创建/更新/查询/详情 `Schema` | 明确必填字段、校验规则与响应脱敏字段 | `admin/schema/dept.py` |
| **3. 写读写与规则** | 继承 `CRUDPlus` + `Service` 业务校验 | 查询默认带 `deleted=0`，规则不符抛语义异常 | `dept_service.py` / `crud_dept.py` |
| **4. 挂路由与门禁** | 选定落脚点，配读写会话与两级权限 | 读用 `CurrentSession`，写用 `CurrentSessionTransaction` | `api/v1/sys/dept.py` |
| **5. 联调与验收** | 接极简前端 + 跑权限/回滚/并发回归 | 401/403 生效、异常自动回滚、并发重名只落 1 条 | 本课 Vibe Coding 套件 |

---

## 二、关键架构抉择：新业务放 `admin` 还是写成独立插件？

动手前先花 30 秒做这个决定，能省去后期大量重构：

| 你的业务特征 | 推荐落脚位置 | 原因说明 |
| :--- | :--- | :--- |
| **强依赖后台用户/部门/菜单的通用小功能** | `backend/plugin/<名称>/`（`extend="admin"`） | 与上游 `admin` 源码零冲突，还白嫖运行期开关 |
| **完全独立的业务域（如电商、AI 工作流）** | `backend/plugin/<名称>/`（应用级 `app` 插件）或 `backend/app/<新应用>/` | 拥有独立路由前缀与清晰边界，方便独立迭代 |
| **需要深度改写系统登录或组织架构** | 直接扩展 `backend/app/admin/` | 需紧耦合修改核心表时再动主目录，并做好 Git 记录 |

---

## 三、改造避坑清单（保留日后升级上游的能力）

为了让你改造完的项目将来还能顺畅合并 FBA 上游的新版本修复，请守住下面 4 条红线：

- **尽量不动核心底座**：`backend/core/`、`backend/common/`、`backend/middleware/`、`backend/database/` 非必要不直接魔改；优先用配置项（`.env`）、插件清单和路由依赖扩展。
- **严守单向依赖**：绝不在 `CRUD` 里反调 `Service`，也绝不在 `API` 里直接写 SQL 或业务重名判断。
- **读写事务分明**：凡涉及写入数据库的接口一律注入 `CurrentSessionTransaction`，绝不自己手动到处 `commit()`。
- **慢任务不进 HTTP**：凡是调大模型、导出大文件、批量发通知，一律写进 `backend/app/task/tasks/` 交给 Celery Worker 异步执行。

---

## 四、第 08 课工程对接速查

当你带着改造方案和专业后端工程师或技术负责人评审时，可以直接这样汇报：

- **落点策略**：新业务优先以独立插件或独立 `app` 接入，尽量不侵入 `core/` 和 `common/`，保留未来平滑同步上游版本的能力。
- **数据一致性**：写入接口全部走 `CurrentSessionTransaction`（`scope='function'`），应用层 Service 查重配合数据库 `(key, deleted)` 复合唯一约束防并发脏写。
- **安全门禁**：写接口标配 `RequestPermission` + `DependsRBAC`，列表查询按需挂 `DataPermissionFilter(Model)`，敏感详情接口补归属校验防 IDOR 越权。
- **交付验收标准**：新功能上线前必须过三关——正常读写与异常回滚、无权限 401/403 拦截、以及目标接口的 RPS 与 P95 摸底。

---

## 五、结果预测题

**问题 1：你用 Vibe Coding 新增了一个“笔记管理”模块，写完发现修改接口里只用了 `CurrentSession` 而不是 `CurrentSessionTransaction`，调用接口返回 200 但刷新页面数据没变。原因是什么？**

<details>
<summary>点我看答案</summary>

因为 `CurrentSession` 只打开普通只读会话，没有开启事务自动提交（`async_db_session.begin()`）。  
把接口参数改成 `CurrentSessionTransaction` 后，函数正常返回前就会自动 `COMMIT` 落盘。

</details>

**问题 2：如果你的项目需要新增“调用外部大模型批量总结 100 篇文档”的功能，应该直接写在 `POST /api/v1/notes/summarize` 里同步等它跑完，还是交给 Celery？**

<details>
<summary>点我看答案</summary>

**必须交给 Celery 异步执行。**  
批量调用大模型往往耗时数十秒甚至数分钟，放进 HTTP 会迅速打满并发连接并导致网关超时；正确做法是 HTTP 投递任务立即返回，Worker 后台跑完写入 PostgreSQL 并经 Socket.IO 推送前端。

</details>

---

## 六、终极动手演练：Vibe Coding 端到端改造套件

下面以**新增一个属于你自己的「项目笔记管理（`note`）」扩展级插件**为例，按顺序把这 3 段提示词交给 AI，就能亲手跑通从后端建表、前端联调到并发/权限回归验收的全流程！

### 演练 1：生成符合 FBA 规范的后端 5 层代码（以插件形式零侵入扩展）

- **实证目的**：让 AI 严格对齐 `notice` 插件与 `dept` 五层范本，零侵入生成你的第一个自有业务模块。
- **Vibe Coding 提示词**：

```text
请先新建一个特性分支 feat/my-note-plugin，严格参考仓库内 backend/plugin/notice/ 的扩展级插件规范与 backend/app/admin/ 的 dept 五层范本，在 backend/plugin/note/ 下新增一个极简“项目笔记”插件：
1. plugin.toml 声明 extend="admin"，路由前缀 prefix="/notes"。
2. Model（sys_note）：含 id、title（唯一约束 (title, deleted)）、content、owner_id（带索引逻辑外键）、status、软删除字段。
3. 补齐 Schema、CRUD（继承 CRUDPlus，查询默认 deleted=0）、Service（新建前校验标题不重复）、API（GET 列表、GET 详情、POST 新建挂 RequestPermission('sys:note:add') + DependsRBAC + CurrentSessionTransaction）。
4. 遵循仓库 ruff 规范与单引号风格，不改动 backend/core/ 和 backend/common/ 任何文件。
```

- **预期现象与结论**：重启服务后 `/docs` 自动出现 `/api/v1/sys/notes` 一整组接口，且你没动过框架核心代码一行。

### 演练 2：生成配套极简前端管理页 + 权限/并发验收脚本

- **实证目的**：一口气配齐前端操作界面和自动化回归脚本，像专业后端团队一样完成交付验收。
- **Vibe Coding 提示词**：

```text
请继续为刚才新增的 /api/v1/sys/notes 接口生成两份仓库外验证工具（不污染项目代码）：
1. 单文件前端页面 note-app.html：支持输入 Bearer Token，完成笔记列表查看、新建笔记表单、重复标题报错展示。
2. 自动化回归脚本 verify_note_module.py（使用 asyncio + httpx）：依次验证
   - 无 Token 访问返回 401；
   - 正常创建一条笔记并能通过列表查回；
   - 并发 10 个同名标题创建请求，验证最终只有 1 条成功落库、无脏数据；
   - 顺手输出 30 并发读取列表的 RPS 与 P95 时延。
```

- **预期现象与结论**：前端页面顺畅增查，回归脚本全绿通过——恭喜你，你不仅彻底看懂了 `fastapi-best-architecture` 的架构与 6 条核心链路，还已经具备了用 Vibe Coding 将它稳健改造成自己项目的完整工程能力！
