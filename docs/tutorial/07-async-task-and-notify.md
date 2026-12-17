# 第 07 课：异步任务与实时通知链路——HTTP 返回后任务在哪里继续

> **阅读预计**：7–8 分钟  
> **本课目标**：追踪第 6 条核心链路，沿着手动执行示例任务（`POST /api/v1/schedulers/{pk}/execute`），彻底分清 **HTTP 投递成功**、**Worker 执行落库** 与 **浏览器收到实时推送** 这三个完全不同的时间点。

---

## 课前术语预热

本课复用消息队列、异步 I/O、RBAC 与 P95 时延，并新引入 6 个后台任务与实时通信概念：

| 术语 | 一句话是什么 | 你能直观体会的现象 |
| :--- | :--- | :--- |
| **生产者 / 消费者** | 投递任务的 Web 进程与执行任务的 Worker | Web 只负责把任务塞进队列，Worker 在后台慢慢消费 |
| **消息代理（Broker）** | 暂存待执行任务消息的中间件队列 | FBA 默认用 Redis，生产环境可切换为 RabbitMQ |
| **Celery Worker** | 独立于 Web 服务的后台任务执行进程 | 哪怕跑 30 秒的重活，也不会卡住 Web 层的 RPS 与 P95 |
| **结果后端（Result Backend）** | 专门持久化任务状态与返回值的存储 | Worker 跑完写入 PostgreSQL，历史记录页面随时可查 |
| **Socket.IO / WebSocket** | 服务端可主动向浏览器发消息的长连接 | 不用反复刷新网页，任务跑完右上角立刻弹出通知 |
| **Redis Pub/Sub 跨进程推送** | 让独立 Worker 进程把事件转交给 Web 推送 | Worker 不直接连浏览器，靠 Redis 广播让 Socket.IO 发出 |

---

## 一、全链路可视化：任务投递、落库与推送时序图

注意观察图中**三个清晰的时间点**：HTTP 在第 2 步就已返回，真正耗时的 30 秒发生在后台 Worker 进程里：

```mermaid
sequenceDiagram
    participant C as 浏览器客户端
    participant W as Web 进程（API + Service）
    participant Q as 消息代理（Redis / RabbitMQ）
    participant WK as Celery Worker
    participant PG as PostgreSQL（结果库）
    participant WS as Socket.IO（经 Redis 共享）

    C->>W: 1. POST /api/v1/schedulers/{pk}/execute
    W->>WK: 探测 Worker 是否在线（control.ping）
    W->>Q: 2. celery_app.send_task() 投递任务
    W-->>C: 时间点 ①：HTTP 200 返回（仅表示已投递）
    Q->>WK: 3. Worker 拉取 task_demo_async
    WK->>WS: before_start 钩子触发“开始执行”
    WS-->>C: 浏览器收到开始通知
    WK->>WK: 4. 后台异步执行耗时 30 秒
    par 结果持久化与完成推送两条支线
        WK->>PG: 5. 时间点 ②：DatabaseBackend 落库 SUCCESS
    and
        WK->>WS: 6. on_success 钩子发出 task_notification
        WS-->>C: 时间点 ③：浏览器收到完成弹窗
    end
```

| 步骤 | 所在进程 | 做什么 | 核心文件 |
| :--- | :--- | :--- | :--- |
| **1** | Web · API | RBAC 鉴权后调用执行服务 | `backend/app/task/api/v1/scheduler.py` |
| **2** | Web · Service | 探测 Worker 并投递任务消息 | `backend/app/task/service/scheduler_service.py` |
| **3** | Worker · 任务 | 消费消息并执行 30 秒耗时任务 | `backend/app/task/tasks/tasks.py` |
| **4** | Worker · 落库 | 将任务状态与返回值写入 PG | `backend/app/task/database.py` |
| **5** | Worker · 钩子 | 触发 Socket.IO 推送实时通知 | `backend/app/task/tasks/base.py` |

---

## 二、核心源码精读（5 个文件，共 48 行）

本课聚焦手动触发、耗时执行、落库与通知主线，先跳过并发锁与定时调度器内部实现（定时任务由 Celery Beat 配合 `DatabaseScheduler` 按同样方式向消息代理投递）。

### 节点 1：任务执行接口（`backend/app/task/api/v1/scheduler.py`）

```python
@router.post(
    '/{pk}/execute',
    summary='执行任务',
    dependencies=[
        Depends(RequestPermission('sys:task:exec')),
        DependsRBAC,
    ],
)
async def execute_task(db: CurrentSession, pk: Annotated[int, Path(description='任务调度 ID')]) -> ResponseModel:
    await task_scheduler_service.execute(db=db, pk=pk)
    return response_base.success()
```

- 和第 04 课学过的一样，写操作先过 `sys:task:exec` 权限标识与 RBAC 鉴权，再交给服务层投递任务。

### 节点 2：探测 Worker 与投递消息（`backend/app/task/service/scheduler_service.py`）

```python
    async def execute(*, db: AsyncSession, pk: int) -> None:
        ...
        workers = await run_in_threadpool(celery_app.control.ping, timeout=0.5)
        if not workers:
            raise errors.ServerError(msg='Celery Worker 暂不可用，请稍后重试')
        task_scheduler = await task_scheduler_dao.get(db, pk)
        if not task_scheduler:
            raise errors.NotFoundError(msg='任务调度不存在')
        try:
            args = list(task_scheduler.args) if task_scheduler.args else None
            kwargs = dict(task_scheduler.kwargs) if task_scheduler.kwargs else None
        except (TypeError, ValueError):
            raise errors.RequestError(msg='执行失败，任务参数非法')
        else:
            celery_app.send_task(name=task_scheduler.task, args=args, kwargs=kwargs)
```

- 投递前先用 `control.ping` 探测是否有在线 Worker，防止 Worker 挂掉时任务静默积压在队列里无人问津。
- 关键事实：`celery_app.send_task(...)` 把消息发给消息代理后函数立刻返回，**HTTP 200 只代表“已投递”，且当前实现不向客户端返回 `task_id`**。

### 节点 3：后台异步任务函数（`backend/app/task/tasks/tasks.py`）

```python
@celery_app.task(name='task_demo_async')
async def task_demo_async() -> str:
    """异步示例任务，模拟耗时操作"""
    await asleep(30)
    return 'test async'
```

- 这段模拟 30 秒的耗时逻辑完全运行在独立的 Celery Worker 进程里，Web 进程在此期间已经把连接释放去接待其他 HTTP 请求了。

### 节点 4：结果持久化落库（`backend/app/task/database.py`）

```python
    def _store_result(self, task_id, result, state, traceback=None, request=None, **kwargs) -> None:  # ruff:ignore[unannotated-parameter]
        session = self.ResultSession()
        with session_cleanup(session):
            task = self._query_task(session, task_id)
            ...
            if not task:
                task = self.task_cls(task_id)
                task.task_id = task_id
                session.add(task)
                session.flush()
            ...
            self._update_result(task, result, state, traceback=traceback, request=request)
            flag_modified(task, 'status')
            session.commit()
```

- Worker 完成任务后，通过自定义结果后端把状态和返回值写入 PostgreSQL；前端后续随时可调用 `GET /api/v1/task-results` 翻看历史记录。

### 节点 5：Worker 生命周期钩子与实时推送（`backend/app/task/tasks/base.py`）

```python
    async def before_start(self, task_id: str, args, kwargs) -> None:  # ruff:ignore[unannotated-parameter]
        ...
        await task_notification(msg=f'任务 {task_id} 开始执行')

    async def on_success(self, retval: Any, task_id: str, args, kwargs) -> None:  # ruff:ignore[unannotated-parameter]
        ...
        await task_notification(msg=f'任务 {task_id} 执行成功')

    def on_failure(self, exc: Exception, task_id: str, args, kwargs, einfo) -> None:  # ruff:ignore[unannotated-parameter]
        ...
        AsyncIOPool.run_in_pool(task_notification, msg=f'任务 {task_id} 执行失败')
```

- 实时通知是通过继承 `TaskBase` 的 **Worker 生命周期钩子**触发的（不是 Celery `link=` 回调，也不是 HTTP 回调）。
- `task_notification` 借助 Redis Pub/Sub 跨进程通信，让 Web 侧的 Socket.IO 服务把 `task_notification` 事件实时推给在线浏览器。

---

## 三、第 07 课工程对接速查

- **严格区分三个时间点**：HTTP 200 = 已入队（投递延迟），PostgreSQL 落库 `SUCCESS` = 执行结束（队列等待 + 执行耗时），Socket.IO 推送 = 浏览器实时感知。
- **消息代理选型**：开发期默认复用 Redis 当 Broker 降低部署成本；生产高可靠场景可切换为 RabbitMQ。
- **持久记录 vs 瞬时推送**：Socket.IO 推送适合用户当前在线时的即时提醒，刷新或离线会错过；重要结果一定要以 PostgreSQL 结果表（`/api/v1/task-results`）为准。
- **保护 Web 吞吐**：凡是超过 1–2 秒的重查询、文件导出、三方 Webhook 或批量邮件，都应放进 Celery 异步解耦，守住 HTTP 主链路的 P95 时延。

---

## 四、结果预测题

**问题 1：如果本地只启动了 FastAPI Web 服务，忘记启动 Celery Worker 进程，调用 `POST /api/v1/schedulers/1/execute` 会把任务悄悄塞进队列，还是直接报错？**

<details>
<summary>点我看答案</summary>

会**直接报错（500 / ServerError）**，提示“Celery Worker 暂不可用，请稍后重试”。  
因为 `TaskSchedulerService.execute` 投递前会先执行 `celery_app.control.ping(timeout=0.5)` 探测在线 Worker，一个都找不到就直接拦截，避免任务变成无主积压。

</details>

**问题 2：用户在浏览器点击执行一个耗时 30 秒的任务后，第 2 秒就关掉了浏览器标签页。后台任务会被取消吗？过 1 分钟再回来还能查到结果吗？**

<details>
<summary>点我看答案</summary>

后台任务**不会被取消**，1 分钟后依然能查到结果。  
因为 HTTP 请求在第 1 秒投递完即结束，任务在独立 Worker 进程中继续执行。  
虽然关掉页面错过了 Socket.IO 瞬时推送，但 `DatabaseBackend` 已把状态与结果写入 PostgreSQL，刷新 `GET /api/v1/task-results` 即可查看。

</details>

---

## 五、动手实证与 Vibe Coding 演练

用下面两个演练亲眼看到“HTTP 秒回 → 30 秒后弹窗推送”的时间差，并量化同步阻塞与异步解耦的性能差距。

### 实验 A：任务触发与 Socket.IO 实时推送看板

- **实证目的**：点按钮触发耗时任务，在页面上同时记录“HTTP 返回时刻”与“Socket.IO 收到开始/成功推送时刻”。
- **Vibe Coding 提示词**：

```text
请帮我在仓库外生成一个单文件 HTML 页面 task-live-board.html（不改后端源码，通过 CDN 引入 socket.io-client）：
1. 输入本地后端地址、Bearer Token 与调度记录 ID（pk）。
2. 自动连接后端 Socket.IO 并监听 task_notification 事件，把收到的每条推送按时间戳追加到事件流。
3. 提供“立即执行任务”按钮调用 POST /api/v1/schedulers/{pk}/execute，并记录“HTTP 200 返回耗时”与“推送到达时间”的时间差。
```

- **预期现象与结论**：点击按钮几百毫秒内就看到 HTTP 200，紧接着收到“开始执行”推送，30 秒后弹出“执行成功”推送，三个时间点一目了然。

### 实验 B：同步阻塞 vs 异步投递的 RPS 与 P95 悬殊对比

- **实证目的**：用本地测压直观感受“把 1 秒慢操作卡在 HTTP 里”和“投递进异步队列立刻返回”在吞吐和延迟上的巨大差距。
- **Vibe Coding 提示词**：

```text
请帮我在仓库外写一个极简独立的对比演示脚本 compare_sync_vs_async.py（使用 FastAPI + httpx + asyncio，不改 FBA 源码）：
1. 构造两个本地测试接口：/slow-inline（内部模拟阻塞耗时 1 秒再返回）和 /fast-enqueue（把任务放入内存异步队列后 5ms 内返回）。
2. 在并发 50 下分别连续请求 100 次，输出两者的 RPS、平均耗时与 P95 时延对比表。
```

- **预期现象与结论**：同步等待接口的 P95 时延直接超过 1–2 秒且 RPS 极低，而异步投递接口的 P95 维持在毫秒级、RPS 高出数十倍，彻底理解异步削峰的工程价值。
