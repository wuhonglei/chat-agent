# MCP 配置与加载机制说明（当前实现）

## 1. 目标

本文档用于说明当前后端如何加载和管理 MCP（Model Context Protocol）服务配置，重点回答：

- MCP 服务从哪里来；
- 哪些服务是本地 FastMCP，哪些是远程配置；
- 如何通过配置控制 Server 的启用/禁用；
- 文档与历史方案的边界。

## 2. 当前 MCP 服务清单

由 `settings.mcp.mcp_servers` 配置驱动（默认值见 `app/schemas/config.py` 的 `MCPConfig.mcp_servers`）：

| Server 名称 | 传输方式 | 模块路径 | 说明 |
|---|---|---|---|
| `time` | fastmcp | `app.mcp.mcp_servers.time_mcp.server` | 时间查询 |
| `weather` | fastmcp | `app.mcp.mcp_servers.weather_mcp.server` | 天气查询 |
| `tavily` | fastmcp | `app.mcp.mcp_servers.tavily_mcp.server` | 联网搜索 |
| `code` | fastmcp | `app.mcp.mcp_servers.code_exec_mcp.server` | Piston 代码执行。LLM 名 `code_execute_code`。地址在 `env.piston_base_url`；默认 `env` 为空，缺键则本 server 注册失败。默认只进普通对话 |
| `file` | fastmcp | `app.mcp.mcp_servers.file_mcp.server` | 文件操作（含 `present_files`、`publish_site`） |
| `skill_manager` | fastmcp | `app.mcp.mcp_servers.skill_manager_mcp.server` | Agent Skill 加载 |
| `shell` | fastmcp | `app.mcp.mcp_servers.shell_mcp.server` | Shell 命令执行（工具 bare 名 `exec`，LLM 侧多为 `shell_exec`） |
| `subagent` | fastmcp | `app.mcp.mcp_servers.subagent_mcp.server` | 子任务委派（bare `delegate_task`，LLM 名 `subagent_delegate_task`）。默认已注册，但**不在**模式列表里，父模型默认看不到 |
| `vision` | fastmcp | `app.mcp.mcp_servers.vision_mcp.server` | 图片分析（bare `analyze`，LLM 名 `vision_analyze`）。默认同时进入普通对话与 Agent 模式 |
| `context7` | http | `url` + `headers`（见 `mcp.mcp_servers`） | Context7 文档检索 |

说明：`normal_mode_servers` / `agent_mode_servers` 默认列表含 `zread`，但内置 `mcp_servers` **不含** `zread` entry。未在 Nacos/环境配置中补充 `zread` 时，该名称只会出现在模式列表里，不会建立连接或暴露工具。

## 3. 配置驱动机制

### 3.1 核心配置：`mcp.mcp_servers`

`MCPConfig.mcp_servers` 是一个 `dict[str, MCPServerEntry]`，每个 entry 定义：

```python
class MCPServerEntry(BaseModel):
    enabled: bool = True                    # 是否启用
    transport: "fastmcp" | "http" | "stdio" # 传输方式
    module: str | None                      # fastmcp: Python 模块路径
    instance: str = "mcp"                   # fastmcp: FastMCP 实例属性名
    url: str | None                         # http: 远程 URL
    headers: dict[str, str]                 # http: 请求头
    command: str | None                     # stdio: 可执行文件
    args: list[str]                         # stdio: 命令行参数
    env: dict[str, str]                     # fastmcp 业务参数，或 stdio 子进程环境变量
```

### 3.2 三种传输方式

| 传输 | 连接方式 | 使用场景 |
|---|---|---|
| `fastmcp` | 进程内通信（`FastMCPTransport`） | 本地 Python MCP Server，零网络开销 |
| `http` | 远程 HTTP（`StreamableHttpTransport`） | 远程 MCP Server |
| `stdio` | 子进程 stdin/stdout（`StdioTransport`） | 外部 MCP Server（npx、uvx 等） |

`MCPConnectionPool.initialize()` 根据 server 实例类型自动选择传输层：
- `FastMCP` 实例 → `FastMCPTransport`
- 字典且含 `url` → `StreamableHttpTransport`
- 字典且含 `command` → `StdioTransport`

### 3.3 配置来源

- 后端统一配置在 `app/core/config.py` 的 `settings` 中加载；
- 优先级（从高到低）：初始化参数 → 环境变量 → .env 文件 → Nacos 配置中心；
- 环境变量使用 `__` 作为嵌套分隔符，如 `MCP__MCP_SERVERS`。

### 3.4 禁用/启用 Server

在配置中设置 `enabled: false` 即可禁用某个 Server，无需修改代码：

键名必须与上一节表格一致。写成 `weather-mcp` 不会关掉 `weather`，只会多出一个没有模式列表引用的条目。

```yaml
# .env 或 Nacos
MCP__MCP_SERVERS='{"weather": {"enabled": false}}'
```

或在配置中：

```yaml
mcp:
  mcp_servers:
    weather:
      enabled: false
```

### 3.5 新增 Server

新增 MCP Server 只需两步：

1. 在 `app/mcp/mcp_servers/<name>/server.py` 创建 FastMCP 实例；
2. 在 `mcp.mcp_servers` 配置中添加对应条目。

无需修改 `registry.py`、`connection_pool.py` 或其他代码。

## 4. 运行时管理机制

### 4.1 Nacos 热更新

当 Nacos 推送配置变更时：

1. `reload_settings()` 重建全局 `settings`（含 `settings.mcp`）；
2. 对比 `mcp.mcp_servers` 的 fingerprint，有变化则调度 `MCPClientManager.reload_async()`；
3. `reload_async` 会 `cleanup` 连接池 → `registry.reload_from_config()` → 重新 `initialize` → 重建 `tools_map`。

`normal_mode_servers` / `agent_mode_servers` 仅影响请求时从 `settings` 读取的 Server 列表，**不触发** MCP 重连。

应用启动时在 `lifespan` 中调用 `register_mcp_reload_target(loop, manager)` 注册事件循环与单例引用。

### 4.2 普通模式与 Agent 模式

`ChatRequest.agent_mode` 决定本轮请求暴露哪组 MCP Server：

| 模式 | 默认 Server 列表 | 说明 |
|---|---|---|
| 普通对话（`agent_mode=0`） | `time`、`weather`、`tavily`、`code`、`context7`、`zread`、`vision` | 面向问答与轻量工具调用 |
| Agent 模式（`agent_mode>0`） | `file`、`skill_manager`、`shell`、`tavily`、`context7`、`zread`、`vision` | 面向文件读写、技能管理与沙箱命令执行。`subagent` 需另行加入本列表才暴露 `subagent_delegate_task` |

这些列表只控制 LLM 可见工具集合；Server 是否真正可用仍取决于
`mcp.mcp_servers` 中是否配置并启用对应项。Agent 模式的虚拟文件系统、`file`
/ `shell` MCP 工具与沙箱约束见 `VFS_AND_SANDBOX.md`。

### 4.3 核心职责

`MCPClientManager` 的核心职责：

1. 初始化所有 MCP 客户端连接（通过 `MCPConnectionPool`）；
2. 拉取并缓存工具列表（`tools_by_server`）；
3. 维护 `tool_name -> server_name` 映射（`tools_map`，键为 **LLM 可见名** `{server}_{bare}`）；
4. 根据工具 schema 过滤无效参数后调用工具（`MCPToolGateway`）。

### 4.4 工具命名双轨

| 阶段 | 示例（tavily / web_search） |
|------|------------------------------|
| MCP `list_tools` | `web_search` |
| 暴露给 LLM / `tools_map` | `tavily_web_search` |
| LLM `tool_call` | `tavily_web_search` |
| `call_tool` 前剥离 | `web_search` |

实现见 `app/mcp/tool_naming.py` 与 `MCPToolGateway`。`ToolUseBlock` 持久化 `name`（LLM 名）、`server_name`、`mcp_tool_name`（裸名）。

#### 唯一 bare 名别名回退

`MCPToolGateway.get_tool_route` 解析顺序：

1. 精确匹配 LLM 可见名（`{server}_{bare}`），例如 `file_present_files`、`file_publish_site`；
2. 若未命中，则按 **MCP bare 名** 在 `tools_map` 中查找；**仅当恰好唯一**时回退成功（如 `present_files` / `publish_site` → `file`）；
3. bare 名跨 Server 冲突（多个候选）或完全未知 → 解析失败。

用途：技能/提示词可写短名；流式 enrich 与持久化仍会通过 `resolve_tool_use_fields` 写成规范 LLM 名，避免历史消息里留下歧义短名。

相关单测：`tests/mcp/test_gateway_tool_names.py`、`tests/mcp/test_tool_naming.py`。

### 4.5 图片分析（`vision_analyze`）

LLM 可见名是 `vision_analyze`（server `vision`，bare `analyze`）。工具本身**不调模型**：校验并读图后返回短文本，像素放在 MCP `structured_content` 里，由 `ToolExecutor._resolve_vision_passthrough` 按当前会话模型是否支持图片分流。

| 参数 | 约束 |
|------|------|
| `image_url` | 必填。三选一：`http`/`https` URL、虚拟路径（如 `/mnt/user-data/uploads/photo.png`）、`data:image/(png\|jpeg\|gif\|webp);base64,...` |
| `question` | 必填 |

取图约束（`app/mcp/mcp_servers/vision_mcp/analyze.py`）：

- 体积上限 10MiB（`Content-Length` 与实际读取都检查）；空文件拒绝。
- 只认 PNG / JPEG / GIF / WebP 魔数，不看响应的 `Content-Type`。data URL 声明的 MIME 必须与魔数一致。
- 远程图：超时 15s，最多 3 次重定向，每一跳都重新做地址检查。URL 不得带用户名或密码。
- 地址检查拒绝回环、私网、链路本地、保留、多播、未指定地址，以及 CGNAT `100.64.0.0/10`。主机名会先解析再判断。
- 虚拟路径走 `resolve_virtual_path(..., READ_ONLY)`，与 file MCP 同一套 VFS。

分流（`image_support` 来自当前聊天模型 `capabilities` 是否含 `image`，不是 `vision` 场景）：

| 当前模型 | 当轮发给模型的内容 | 落库 / SSE / 历史重放 |
|----------|--------------------|------------------------|
| `image_support=true` | `llm_content`：引导句「下面是图片。请直接根据图片回答……问题：{question}」加一张 `image_url` | `content` 固定为「图片已交给当前模型直接查看。问题：{question}」 |
| `image_support=false` | 调用 `resolve_scenario("vision")`（`ask_vision_model`），把回答写进 `content` | 同一段回答文本；`llm_content` 为空 |

`ToolResultMessage.llm_content` 标记了 `exclude=True`，不进数据库，历史重放也不会把这张工具图再发给模型。`project_messages_for_provider` 只在当轮把 `llm_content` 投影成 OpenAI `image_url` content list。挂了 `llm_content` 时跳过工具结果压缩。像素 token 按 data URL 解码后的宽高估算：`ceil(高/28) * ceil(宽/28) + 2`（`TokenCalculator`）；解不出尺寸时退回把 URL 当文本计 token。

`vision` 场景仍是启动必填项：`default_model` 与 `alternatives` 引用的模型都必须带 `image` 能力，否则进程起不来。仓库里 `resolve_scenario("vision")` 的调用点只有 `ask_vision_model`（主模型不支持图片时的兜底）。标题生成走 `title_generation` 场景，用户消息里的图片由 `build_title_user_message_for_llm` 直接附在标题请求上，不经过这个工具。

和用户消息里的图片是两条路：

- 用户气泡里的图片由 `build_user_content_for_llm` 变成 user 消息的 `image_url` part，历史每轮从 `content_blocks` 重读字节，不经 `vision_analyze`。
- 能解析出虚拟路径时，每张图（含单图）前面有文本标注 `[图片 {序号}/{总数}：{虚拟路径}]`。路径来自 `storage_key`（`{uploads_prefix}` 接 key 去掉第一段会话 id），同一条消息重复组装保持一致。拿不到路径时，多图退化为 `[图片 i/n]`，单图不加标注。
- 本轮请求的 `content_blocks` 含图片且所选模型 `image_support=false` 时，`POST /api/chat/stream` 返回 `400 当前模型不支持图片输入`。前端在输入区或历史消息已有图片时禁用这类模型。
- Agent 模式的 `read_file` 按扩展名拒绝图片（含 bmp/ico/tif/heic/heif/avif），错误文案指向 `vision_analyze`。该工具实际只接受 png/jpeg/gif/webp。工具描述要求：消息里已经是图片内容的，用模型自己的视觉看，不要再调这个工具。系统提示词目前不写这条规则。
- SSE 与落库的 `tool_result` 只有 `content` 字符串，没有 data URL。主模型直传时这段字符串是短桩；兜底时是视觉模型的回答文本。

相关单测：`tests/mcp/mcp_servers/vision_mcp/test_analyze.py`、`tests/agents/test_vision_passthrough.py`。

历史消息的补全原本依赖一次性脚本 `backend/scripts/backfill_tool_use_block_names.py`（补全
`server_name` / `mcp_tool_name`）。该脚本从未纳入版本库、现已不存在，对应的单测
`tests/mcp/test_backfill_tool_names.py` 也已删除——它按路径加载该脚本，缺文件时会在 pytest
**收集阶段**直接 `FileNotFoundError`（会让整个 `uv run pytest` 中断）。如需重新迁移历史消息，
按上面的字段约定重写该脚本。

### 4.6 代码执行（`code` / Piston）

HTTP 契约、超时差异和 curl 示例见 `backend/README.md` 的「代码执行（Piston）」。这里只记配置和加载。

| 项 | 现网 |
|---|---|
| Server 键 | `code`（`CODE_SERVER`）。不是 `code-exec-mcp` |
| 业务参数 | `mcp.mcp_servers.code.env.piston_base_url` |
| LLM 工具 | `code_execute_code`。`list_runtimes` 在模块加载时禁用 |
| 默认可见性 | `normal_mode_servers` 含 `code`；`agent_mode_servers` 不含。Agent 模式默认用 `shell_exec` |
| 注册 | `MCPRegistry._inject_server_config` 在 import server 之前调用 `code_exec_mcp.config.configure` |

`configure` 经 `require_env` 读取 `piston_base_url`。缺键时抛出 `KeyError: Missing MCP server env key: 'piston_base_url'`。`_load_from_config` 捕获后打 `Failed to register MCP Server`，跳过该 server，进程继续启动。内置默认 `env` 是空字典，所以只靠代码默认值时 `code` 不会进工具列表。

HTTP `POST /api/code/execute` 不走 `get_config()`，而是直接读 `settings.mcp.mcp_servers["code"].env["piston_base_url"]`。同一处缺失在 HTTP 上是未捕获 `KeyError`，响应 HTTP 500。

工具侧 `run_timeout` 默认 3000 毫秒；HTTP 写死 30000 毫秒。两边都把 `version` 默认成 `*`。沙箱限制写在 `execute_code` 的工具描述里：无 `pip`/`npm install`、无出站网络、结果必须打印出来。

## 5. 与历史方案差异

- **旧方案**：`registry.py` 硬编码 import 所有 Server 实例；
- **新方案**：`registry.py` 从 `settings.mcp.mcp_servers` 读取配置，通过 `importlib` 动态加载；
- 行为完全等价，默认配置下加载的 Server 列表不变。

## 6. 建议维护方式

- Server 列表以 `settings.mcp.mcp_servers` 默认值为准（`app/schemas/config.py`）；
- 每个 Server 的业务参数（API Key 等）写在 `mcp.mcp_servers.<name>.env`（http 类用 `url`/`headers`）；`MCPRegistry` 加载 server 模块前调用对应 `mcp_servers/*/config.configure(entry)` 注入，各 server 通过 `get_config()` 读取；
- 若新增 MCP Server，需同步更新：
  - `MCPConfig.mcp_servers` 默认值；
  - 对应的 Server 实现模块。
