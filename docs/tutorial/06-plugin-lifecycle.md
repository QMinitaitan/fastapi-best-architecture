# 第 06 课：插件装配与启停链路——通知接口如何接入与开关

> **阅读预计**：7–8 分钟  
> **本课目标**：追踪第 5 条核心链路，以内置通知公告插件（`notice`）为例，彻底分清插件机制里的两件事：**装配期挂载路由** 与 **运行期 Redis 开关检查**。

---

## 课前术语预热

本课复用装配期、路由前缀、Redis 与路由依赖注入，并新引入 4 个插件化核心概念：

| 术语 | 一句话是什么 | 你能直观体会的现象 |
| :--- | :--- | :--- |
| **插件清单（Manifest）** | 描述插件身份与挂载规则的 `plugin.toml` | 不看业务代码，只读这份配置就知道它挂在哪个 URL |
| **扩展级 vs 应用级插件** | 寄生现有模块（`extend`）vs 独立路由（`app`） | `notice` 扩展进 `admin`，自动共用 `/api/v1/sys` 前缀 |
| **拓扑排序** | 按插件间的 `depends_on` 依赖排定加载先后 | 若插件 B 依赖插件 A，系统会自动先装配 A 再装配 B |
| **装配挂载 vs 运行开关** | 启动时把路由装入表 vs 请求时查 Redis 放行 | 装新插件需重新装配，已装插件点一下开关秒级启停 |

---

## 一、全链路可视化：插件挂载与运行期开关图

把“启动装入路由”和“请求过来查开关”画在同一张图里，就能一眼分清两个阶段：

```mermaid
flowchart TD
    subgraph S1["阶段一 · 装配期（启动时执行一次）"]
        A["1. 扫描 plugin/ 目录，读取 notice/plugin.toml"] --> B["2. 校验配置并同步启停状态到 Redis"]
        B --> C["3. 拓扑排序后，将 notice 路由注入 admin/sys"]
        C --> D["4. 导入主路由，再挂应用级插件形成最终路由"]
    end
    subgraph S2["阶段二 · 运行期（每次请求执行）"]
        E["5. GET /api/v1/sys/notices/1 到达"] --> F["6. PluginStatusChecker 查 Redis 启停状态"]
        F -->|已启用| G["通过 JWT 认证，进入 get_notice 返回公告"]
        F -->|已停用| H["直接抛错拦截：插件 notice 未启用"]
    end
    D -. "所有插件路由均附带状态检查依赖" .-> F
```

| 步骤 | 所在阶段 | 做什么 | 核心文件 |
| :--- | :--- | :--- | :--- |
| **1** | 装配期 · 清单 | 声明 `extend="admin"` 与 `/notices` | `backend/plugin/notice/plugin.toml` |
| **2** | 装配期 · 发现 | 校验清单并把状态缓存入 Redis | `backend/plugin/core.py` |
| **3** | 装配期 · 注入 | 把插件路由注入目标路由并挂检查器 | `backend/plugin/router.py` |
| **4** | 运行期 · 开关 | 每次请求查 Redis 校验插件是否启用 | `backend/plugin/status.py` |
| **5** | 运行期 · 业务 | 通过开关与 JWT 后进入通知接口 | `backend/plugin/notice/api/v1/sys/notice.py` |

---

## 二、核心源码精读（5 个文件，共 49 行 Python + 5 行配置）

本课聚焦清单解析、路由注入和状态检查，先跳过插件依赖自动下载与初始化 SQL 导入。

### 节点 1：插件清单声明（`backend/plugin/notice/plugin.toml`）

```toml
[app]
extend = "admin"

[api.notice]
prefix = "/notices"
tags = "系统通知公告"
```

- `extend = "admin"` 表明 `notice` 是**扩展级插件**，它会顺着目录结构 `api/v1/sys/notice.py` 精准嫁接到 `admin` 应用的 `api/v1/sys` 路由器下。
- 由此即可直接推导出它的最终 URL：`/api/v1` + `/sys` + `/notices` = `/api/v1/sys/notices`。

### 节点 2：发现插件并同步状态至 Redis（`backend/plugin/core.py`）

```python
        for plugin in plugins:
            plugin_config = run_await(load_plugin_config)(plugin)
            plugin_type = validate_plugin_config(plugin, plugin_config)
            validate_plugin_files(plugin)

            # 补充插件信息
            plugin_config['plugin']['name'] = plugin
            plugin_cache_key = f'{settings.PLUGIN_REDIS_PREFIX}:{plugin}'
            plugin_cache_info = run_await(current_redis_client.get)(plugin_cache_key)
            plugin_config['plugin']['enable'] = get_plugin_enable(plugin_cache_info, StatusType.enable.value)
```

- 扫描到每个插件后，先校验配置和目录完整性，再查 Redis 保留已有启停状态（首次启动默认启用），随后写回 Redis 供运行期查询。

### 节点 3：拓扑排序与自动挂载检查器（`backend/plugin/router.py`）

先看总装配顺序：

```python
    extend_plugins, app_plugins = parse_plugin_config()
    plugins = extend_plugins + app_plugins
    ordered_plugins = resolve_plugin_order(plugins)

    for plugin in ordered_plugins:
        if plugin.api is not None:
            inject_extend_router(plugin)

    # 主路由，必须在扩展级插件路由注入后，应用级插件路由注入前导入
    from backend.app.router import router as main_router

    for plugin in ordered_plugins:
        if plugin.routers is not None:
            inject_app_router(plugin, main_router)
```

- 注意注释揭示的巧妙时序：**必须先注入扩展级插件**（把 `notice` 塞进 `admin` 的子路由），**再导入主路由**（把组装完的 `admin` 连同扩展插件一起收进来），最后挂上应用级插件。

再看 `inject_extend_router()` 如何完成路由挂载：

```python
                # 获取目标 app 路由
                relative_path = os.path.relpath(root, plugin_api_path)
                app_name = plugin.extend
                target_module_path = f'backend.app.{app_name}.api.{relative_path.replace(os.sep, ".")}'
                target_module = import_module_cached(target_module_path)
                target_router = getattr(target_module, 'router', None)
                if not target_router or not isinstance(target_router, APIRouter):
                    raise PluginInjectError(_invalid_router_msg(plugin.name, module_path, '扩展级'))

                # 将插件路由注入到目标路由中
                target_router.include_router(
                    router=plugin_router,
                    prefix=prefix,
                    tags=[tags] if tags else [],
                    dependencies=[Depends(PluginStatusChecker(plugin.name))],
                )
```

- 关键在最后一行 `dependencies=[Depends(PluginStatusChecker(plugin.name))]`：注入路由时自动给整组插件接口套上状态检查器，插件业务代码完全无需手写开关判断。

### 节点 4：运行期 Redis 状态开关（`backend/plugin/status.py`）

```python
    async def __call__(self, connection: HTTPConnection) -> None:
        plugin_info = cast(
            'str | None',
            await redis_client.get(f'{settings.PLUGIN_REDIS_PREFIX}:{self.plugin}'),
        )
        ...
        if get_plugin_enable(plugin_info, StatusType.disable.value) != str(StatusType.enable.value):
            raise errors.ServerError(msg=f'插件 {self.plugin} 未启用，请联系系统管理员')
```

- 每次请求到达插件接口，都会先查 Redis 中的插件配置；一旦后台把 `enable` 改成停用，所有正在运行的 Web 进程无需重启就能立刻拦截请求。
- 如果缓存意外丢失，中间省略的逻辑还会调用 `repair_plugin_cache` 自动修复。

### 节点 5：清爽的插件业务接口（`backend/plugin/notice/api/v1/sys/notice.py`）

```python
router = APIRouter()

@router.get('/{pk}', summary='获取通知公告详情', dependencies=[DependsJwtAuth])
async def get_notice(
    db: CurrentSession, pk: Annotated[int, Path(description='通知公告 ID')]
) -> ResponseSchemaModel[GetNoticeDetail]:
    notice = await notice_service.get(db=db, pk=pk)
    return response_base.success(data=notice)
```

- 经过前面 4 个节点的自动装配，插件自己的 API 文件和普通 `admin` 模块一样简洁，直接复用 `DependsJwtAuth`、`CurrentSession` 和 `response_base`。

---

## 三、第 06 课工程对接速查

- **明确区分两个阶段**：把新插件文件夹放进 `backend/plugin/` 需要应用重新装配（开发模式可由热重载触发）才能进入路由表；已装配插件的启停切换则是改 Redis 状态，运行期秒级生效。
- **扩展级 vs 应用级选型**：如果是给现有后台加子功能（如公告、工单扩展），选 `extend = "admin"` 复用前缀与体系；如果是完全独立的大业务模块，选应用级插件避免与 `admin` 耦合。
- **无侵入开关设计**：路由注入阶段统一附加 `PluginStatusChecker`，业务接口零冗余代码，多实例水平扩容下共享同一份 Redis 开关状态。

---

## 四、结果预测题

**问题 1：如果管理员在后台调用插件状态接口停用了 `notice` 插件，重启服务之前访问 `GET /api/v1/sys/notices/1` 会收到 404 还是“插件未启用”错误？**

<details>
<summary>点我看答案</summary>

会收到**“插件 notice 未启用”错误**（不是 404）。  
因为路由在装配期已经挂进路由表，请求仍能匹配到路径，但在进入 `get_notice` 前会被 `PluginStatusChecker` 查 Redis 拦下。

</details>

**问题 2：如果在生产环境（未开启热重载）直接往 `backend/plugin/` 复制了一个全新插件目录，不重启服务能直接访问它的新接口吗？**

<details>
<summary>点我看答案</summary>

**不能。**  
新插件的路由需要经由 `build_final_router()` 在装配期注入 FastAPI 路由表，运行期开关只控制已经挂载好的插件路由。

</details>

---

## 五、动手实证与 Vibe Coding 演练

用下面两个演练亲手感受“公告插件正常对外服务 → 切换 Redis 开关 → 不重启秒级拦截”的完整过程。

### 实验 A：极简前端公告条（接入内置 `notice` 插件）

- **实证目的**：用单页 HTML 接入扩展级插件接口 `/api/v1/sys/notices`，验证插件与主应用共享认证和统一响应格式。
- **Vibe Coding 提示词**：

```text
请帮我在仓库外生成一个单文件 HTML 页面 notice-banner.html（不改后端源码）：
1. 输入本地后端地址与 Bearer Token，点击“拉取系统公告”调用 GET /api/v1/sys/notices。
2. 成功时顶部以醒目公告条展示最新一条通知标题，下方列出分页结果；失败时高亮展示后端返回的完整错误消息。
```

- **预期现象与结论**：插件启用时前端顺畅展示公告列表，体验与 `admin` 原生接口完全一致。

### 实验 B：不重启服务实证运行期插件开关

- **实证目的**：在后端持续运行不重启的前提下停用 `notice` 插件，刷新前端页面亲眼验证秒级拦截与恢复。
- **Vibe Coding 提示词**：

```text
请帮我写一个仓库外小脚本 toggle_notice_plugin.py（或告诉我对应的 curl/PowerShell 请求命令，不改项目源码）：
1. 调用 FBA 内置的插件状态切换接口（参考 backend/app/admin/api/v1/sys/plugin.py），一键切换 notice 插件的启用/停用状态。
2. 切换后立即请求一次 GET /api/v1/sys/notices 并打印状态码与提示信息，验证无需重启服务即刻生效。
```

- **预期现象与结论**：停用后立刻刷新实验 A 的公告页，页面瞬间弹出“插件 notice 未启用”错误；再次启用后刷新又秒级恢复，彻底分清装配挂载与运行开关。
