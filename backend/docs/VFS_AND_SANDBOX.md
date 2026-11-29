# VFS 与沙箱执行手册（当前实现）

**最后核对**：2026-11-08

## 1. 适用范围

本文档说明 Agent 模式下的会话文件系统、虚拟路径映射、`file` / `shell`
MCP 工具和沙箱执行后端。它面向维护后端、MCP 工具或 Agent 文件能力的开发者。

命名约定：MCP **server 键**仍是 `shell`；工具 **bare 名**是 `exec`；LLM 可见名通常为
`shell_exec`（见 `app/mcp/constants.py` 的 `SHELL_SERVER` / `SHELL_BARE` / `SHELL_LLM`）。

对应源码：

- 路径布局：`app/vfs/paths.py`
- 技能目录 / 加载渲染：`app/agent_skills/`、`app/mcp/mcp_servers/skill_manager_mcp/load_skill.py`
- 虚拟路径解析与权限：`app/vfs/resolver.py`、`app/vfs/mapper.py`
- File MCP：`app/mcp/mcp_servers/file_mcp/`（含 `present_files`、`publish_site`）
- 已发布站点快照（**不在** `user_data`）：`backend/data/sites/{slug}/{version}/` + `current` 软链；路径助手 `Paths.site_*`
- Shell MCP：`app/mcp/mcp_servers/shell_mcp/`（工具名 `exec`）
- 沙箱执行器：`app/sandbox/`
- 配置：`app/schemas/config.py` 的 `MCPConfig`、`SandboxConfig`
- 工具结果落盘/截断：`docs/TOOL_RESULT_AND_CONTEXT.md`

## 2. 磁盘目录与虚拟路径

用户数据统一放在 `backend/data/user_data/{user_id}/` 下。会话级数据按
`conversation_id` 隔离。侧栏文件树不走下面的虚拟路径，而是
`GET /api/user_data/{conversation_id}/...`，根是整个会话目录。契约见
`frontend/docs/conversation.md` §8.1。

```text
backend/data/user_data/{user_id}/
├── skills/                         # 用户自定义 skills
└── conversations/{conversation_id}/
    ├── workspace/                  # Agent 可读写工作区
    ├── uploads/                    # 用户上传文件，只读挂载给 Agent
    └── outputs/                    # Agent 最终产物，可读写
```

Agent 和 MCP 工具不应暴露磁盘路径，应使用虚拟路径：

| 虚拟路径前缀 | 磁盘位置 | 权限 | 典型用途 |
|---|---|---|---|
| `/mnt/user-data/workspace/` | `conversations/{conversation_id}/workspace/` | 读写 | 中间文件、代码草稿、临时分析 |
| `/mnt/user-data/uploads/` | `conversations/{conversation_id}/uploads/` | 只读 | 读取用户上传的 PDF、表格、文本等 |
| `/mnt/user-data/outputs/` | `conversations/{conversation_id}/outputs/` | 读写 | 需要交付给用户的最终文件 |
| `/mnt/skills/custom/` | `data/user_data/{user_id}/skills/` | 读写 | 用户自定义 skill |
| `/mnt/skills/public/` | `backend/skills/public/` | 只读 | 内置公共 skill |
| `/mnt/skills/` | `backend/skills/` | 只读 | skills 根目录兜底映射 |

`PathResolver` 会拒绝绝对路径逃逸、`..`、`.git`、`.ssh`、`.aws`、
`.cursor`、`__pycache__` 和 `.env` 等敏感路径片段。`VirtualPathMapper`
负责将返回值中的磁盘路径替换回虚拟路径，避免把宿主机目录暴露给前端或 LLM。

### 2.1 Agent 技能目录注入

`agent_mode > 0` 时，`ChatSessionAgent` 通过 `get_skill_registry(user_id).list_manifests()`
收集内置 + 用户 skill，把**名称与 description 摘要**写入 system prompt 的
`<available_skills>`（`format_catalog_entries`）。目录不含 SKILL.md 全文。

模型要执行某 skill 时，必须先调 `skill_manager_load_skill`（参数 `name` 为目录中的精确名称）。
加载结果是 `<skill_content>` XML（`agent_skills/render.py`）：含 base directory 与
`<skill_instructions>`。相对路径按该 base（通常 `/mnt/skills/public/{name}` 或
`/mnt/skills/custom/{name}`）解析，再用 file 工具按需读取。`load_skill` 的 L1
硬上限覆盖为 `0`（跳过单条阈值，见 `TOOL_RESULT_AND_CONTEXT.md`）。

前端 `SkillLoadToolResult` 会解析同一段 XML，在工具块里展示技能说明。

### 2.2 内置技能 `diagram-design`

目录：`backend/skills/public/diagram-design/`（MIT，上游 cathrynlavery/diagram-design，frontmatter `version` 为 `2.6`）。`SKILL.md` 的 `name` 与目录名都是 `diagram-design`。正文约 3.0 万字符；frontmatter `description` 约 850 字符，写入 `<available_skills>` 时只做空白折叠，不截断（`format_catalog_entries`）。

何时出现在模型上下文：

- 只有 `agent_mode > 0` 才会注入技能目录。默认 `agent_mode_servers` 包含 `skill_manager`。默认 `normal_mode_servers` 不含它，普通对话没有 `skill_manager_load_skill`。
- 服务端没有单独开关，也不会在 `diagram-design` 与 `design-doc-mermaid` 之间做路由。两条都在目录里时，模型只看到各自的名称和 description。
- 用户技能目录 `data/user_data/{user_id}/skills/` 在内置目录之后扫描。frontmatter `name` 相同的用户技能覆盖这条内置记录。
- 注册表按 `user_id` 做 `lru_cache`。`load_skill` 会重读已缓存路径上的 `SKILL.md` 正文。新增技能目录，或要让目录摘要跟上 frontmatter 修改，需要进程重启，或调用 `invalidate_skill_registry()`。`write_file` / `edit_file` 只在写入用户自定义技能时清这层缓存。

交付与预览：

- 技能正文要求产物是单文件 HTML：内联 SVG，CSS 写在文件内；默认放行的外部资源是 Google Fonts 样式表。默认色仍是 paper `#f5f5f5`、ink `#2d3142`、accent `#bf4520` 时，技能文本要求先问用户。这是提示词里的门禁，服务端不检查色值。
- 可写位置是 `workspace/`、`outputs/`、`skills/custom/`。助手消息里的预览卡片来自成功的 `file_present_files`（参数 `filepaths`），且路径必须已经在 `/mnt/user-data/outputs/` 下。写在 `workspace/` 的 HTML 仍会出现在侧栏文件树。
- 侧栏把 `.html` 交给 `HtmlFilePreview`（`frontend/docs/conversation.md` §8）。未发布且不少于 50 行时用 `srcDoc`。这是浏览器绘图，不读 §4.4 的 fontconfig，也不调用 `cairosvg`。

脚本在 `/mnt/skills/public/diagram-design/scripts/`。public 技能只读挂载。local Shell 允许这个虚拟前缀（`shell_mcp/virtual_paths.py` 的 `_is_allowed_absolute_path`）。脚本要落盘时，输出路径放在 `workspace/` 或 `outputs/`。`export_svg.py` 省略输出路径时，写到源文件旁边；源文件若在 public 技能目录里，这次写入会失败。

| 脚本 | 依赖 | 行为 |
|---|---|---|
| `self_check.py` | 标准库 | 检查可访问 SVG、单文件约束、viewBox、动效结构。本仓库里的自检入口 |
| `export_svg.py` | 标准库 | 抽出独立 SVG。`--system-fonts` 去掉 Google Fonts `@import` |
| `export_png.py` | `playwright` 与 Chromium | 打开 HTML，只截第一块 `<svg>`。`pyproject.toml`、`uv.lock`、`backend/Dockerfile` 都没有 Playwright |
| `drawio_extract.py` / `mermaid_extract.py` / `excalidraw_extract.py` | 标准库 | 从 draw.io、Mermaid、Excalidraw 打摘要，不负责画图 |

技能正文提到的 `scripts/verify-geometry.py`、`verify-motion.py` 和 `lint-skin.py` 是上游仓库的门禁，当前目录里没有这些文件。

`export_png.py` 在导入时就需要 `playwright`。默认 Docker 沙箱 `network_enabled=false`。脚本若已能打开页面，`networkidle` 等待超时（默认 15 秒）后会 `window.stop()`，用回退字体截图，并向 stderr 打印 webfont warning。当前镜像没有 Playwright，命令会停在 import。这条 PNG 链路和 §4.4 的 `cairosvg` 相互独立。

`skill_manager_load_skill` 的单条硬上限覆盖是 `0`，因此跳过单条阈值。同轮合计仍受 `turn_budget_chars`（默认 80000）约束；超出时从最大的工具结果开始强制压缩，这次加载也可能被落成预览。单次正文本身低于该默认预算。之后按需读取的 `references/`、`assets/` 走 `file_read_file`，该工具在豁免名单里。详见 `TOOL_RESULT_AND_CONTEXT.md`。

## 3. File MCP 工具

默认 `agent_mode > 0` 时会向 LLM 暴露 `file` server；普通对话模式默认不暴露。
工具名在 LLM 侧带 server 前缀，例如 `file_read_file`。

| 工具 | 行为 | 关键约束 |
|---|---|---|
| `read_file` | 读取虚拟路径文本文件，支持 `offset`/`limit` 分页 | 只能读已存在文件；默认 `limit=2000` 行且上限 2000；**豁免**工具结果硬上限（见上下文文档）。扩展名 png/jpg/jpeg/gif/webp/bmp/ico/tif/tiff/heic/heif/avif 以及图片魔数会被拒绝；其中只有 png/jpeg/gif/webp 能交给 `vision_analyze`（见 `MCP_CONFIG_ANALYSIS.md`）。PDF/Office 优先读 `uploads/derived/` 下的 Markdown |
| `write_file` | 写入或追加文件 | 只能写 `/workspace/`、`/outputs/`、`/skills/custom/`；单次内容默认最多 100000 字符 |
| `edit_file` | 精确字符串替换 | 默认要求 `old_string` 唯一；多处替换需显式 `replace_all=true` |
| `search_files` | 用 ripgrep 搜索内容或文件名 | 默认搜索当前会话 `workspace`；返回路径会转换为虚拟路径 |
| `present_files` | 将产物标记为可展示给用户 | 只接受 `/mnt/user-data/outputs/` 下已存在的**文件**（目录被拒） |
| `publish_site` | 把 outputs 快照发布到 `{slug}.{public_base_domain}` | schema **无 slug**；`source` 须在 outputs 下且含 `index.html`；LLM 名 `file_publish_site`。契约见 `docs/web_app/webapp-publish-plan.md` |

`write_file` / `edit_file` 在写入 `workspace/` 或 `outputs/` 前调用
`ensure_write_quota`。统计根是 `sandbox_work_dir`，只累加 `workspace/` 里已有文件，
上限 `MAX_WORKSPACE_BYTES = 2000 * 1024 * 1024`（约 2 GiB，`app/utils/workspace.py`）。
已存在的 `outputs/` 不在这次扫描里；本次准备写入的字节会计入比较。
`skills/custom` 不调用该检查。

### 示例

```json
{
  "file_path": "/mnt/user-data/workspace/analysis/result.md",
  "content": "# 分析结果\n..."
}
```

完成最终交付时先写到 outputs，再调用 `present_files`：

```json
{
  "filepaths": ["/mnt/user-data/outputs/report.md"]
}
```

用户明确要求公网 URL 时再调 `publish_site`（不要在 `present_files` 后自动发布）：

```json
{
  "source": "/mnt/user-data/outputs/app-dist",
  "visibility": "unlisted"
}
```

单页 HTML 可用 `"/mnt/user-data/outputs"` 或 `"/mnt/user-data/outputs/index.html"`。省略 `source` 时先找 `app-dist`，不存在再回退 `outputs/`。快照写到独立的 `data/sites/{slug}/`，不走 VFS 映射、不计入会话 workspace 配额。

## 4. Shell MCP（工具 `exec`）与沙箱后端

`shell` server 只在 Agent 模式默认暴露；LLM 调用的工具名是 `shell_exec`（bare：`exec`）。
每个 `(user_id, conversation_id)` 会懒创建一个会话级 `ShellExecutor`，工作目录固定为
当前会话 workspace。

超长命令输出还会受工具结果硬上限约束（LLM 名 `shell_exec` 单条 20000 字符，见
`TOOL_RESULT_AND_CONTEXT.md`），与下方 `SANDBOX__OUTPUT_LIMIT` 是不同层。

### 4.1 配置

`SandboxConfig` 当前默认：

| 配置 | 默认值 | 说明 |
|---|---:|---|
| `SANDBOX__BACKEND` | `local` | `local` 或 `docker` |
| `SANDBOX__TIMEOUT` | `600000` | executor 入参再夹一次，毫秒；不是 LLM 可见上限 |
| `SANDBOX__NETWORK_ENABLED` | `false` | 只约束 Docker 后端；`local` 走宿主机网络 |
| `SANDBOX__OUTPUT_LIMIT` | `50000` | executor 层输出截断上限 |

命令超时分四层，后一层看不到被前一层拒绝的值：

| 层 | 默认 | 上限 | 代码 |
|---|---:|---:|---|
| LLM 工具参数 `timeout` | `60000` ms | schema `le=300000`（5 分钟）；数字字符串会先转成 int | `shell_mcp/server.py` |
| `ShellTool.execute` | 参数缺省时才用 `30000` | `ShellMCPConfig.max_timeout_ms` 默认 `600000` | 工具路径总会传入 timeout，这层 30000 通常走不到 |
| `ShellExecutor` | — | `min(timeout, SANDBOX__TIMEOUT)` | `shell_mcp/executor.py` |
| local / docker 进程等待 | — | `min(请求秒数, 600)` | `local_executor.py` / `docker_executor.py` |

因此模型能设的有效范围是 **1–300000 ms，默认 60 秒**。网关对 `shell` + `exec` 的 `call_tool` 超时是 `None`，不再套 `MCPToolGateway.TOOL_CALL_TIMEOUT_SECONDS`（其它工具仍是 60 秒）。

其它 Shell 限制：

- 最大命令长度：50000 字符（`ShellMCPConfig.max_command_chars`，**大于**该长度才在 audit 层拒绝，见 §5.1）
- 最大展示输出：50000 字符
- 高风险模式与 local 路径白名单是两层，返回文本不同，见 §5

每次执行都会按当前 `settings` 组环境变量。`models.providers.dashscope.api_key` 非空时写入 `DASHSCOPE_API_KEY`，供 `image-generation` 脚本（`generate.py`，模型 `qwen-image-3.0-pro`）读取。Nacos 换密钥后，**下一条**命令用新值；空密钥不会把变量写成空串。`local` 后端先继承进程环境再覆盖；Docker 后端只带沙箱自己的环境，没有这份密钥就没有 `DASHSCOPE_API_KEY`。Docker 且 `network_enabled=false` 时，生图的出站 HTTPS 会被关掉。

### 4.2 local 后端

`local` 后端在宿主机以会话 workspace 为 `cwd` 执行命令。执行前会：

1. 校验命令中的绝对路径与 `cd` / `pushd`（允许前缀见 §5.2）；
2. 将虚拟路径替换成宿主机物理路径；
3. 执行后把 stdout/stderr 中的物理路径再替换回虚拟路径。

命令字符串里的虚拟路径会被 `virtual_paths` 替换，但 **Python 脚本内部** 的
`open("/mnt/user-data/workspace/...")` 不会（宿主机通常没有 `/mnt`）。
local 模式因此注入进程内路径 shim，见 4.2.1。

路径扫描实现在 `shell_mcp/virtual_paths.py`：正则会跳过引号内部与 **heredoc 正文**
（`<<` / `<<-`，不含 `<<<`），避免把 heredoc 内嵌路径或注释里的 `//`、JS/TS 的
`@/` 导入别名误判为宿主机绝对路径。单行引号若整段就是绝对路径，仍会单独检查
（`cat "/etc/passwd"`），见 §5.2。

因此开发和排障时，即使实际运行在本机，也应让 Agent 使用虚拟路径。例如：

```bash
python /mnt/user-data/workspace/scripts/analyze.py /mnt/user-data/uploads/data.csv
```

不要让 Agent 直接引用 `backend/data/user_data/...` 的物理路径。

#### 4.2.1 local_vfs_shim（脚本内 `/mnt` 映射）

意图：命令行里的虚拟路径已被替换，但脚本内部仍可能写死 `/mnt/user-data/...`。
shim 让这些路径在本机 Python 进程里落到会话物理目录。

注入链路：

1. `ShellExecutor._build_shell_env`（仅 `backend=local`）调用
   `build_path_mappings(user_id, conversation_id)`，把 JSON 写入
   `CHAT_AGENT_VFS_MAPPINGS`（最长虚拟前缀优先，避免
   `/mnt/user-data` 抢先于 `/mnt/user-data/workspace`）。
2. 同时把 custom skills 物理目录写入 `USER_SKILLS_DIR`。
3. `LocalSandboxExecutor` 若看到该环境变量，把
   `app/sandbox/local_vfs_shim/` 插到 `PYTHONPATH` 最前。
4. 子进程加载 `sitecustomize.py` → `vfs_map.apply_path_patches()`。
5. 补丁失败时 **静默跳过**（不阻断命令），脚本会按原路径打开并可能
   `FileNotFoundError`。

当前映射键（虚拟 → 物理）：

| 虚拟前缀 | 物理目录 |
|---|---|
| `/mnt/user-data/workspace` | 会话 `workspace/` |
| `/mnt/user-data/uploads` | 会话 `uploads/` |
| `/mnt/user-data/outputs` | 会话 `outputs/` |
| `/mnt/skills/custom` | 用户 `skills/` |
| `/mnt/skills/public` | `backend/skills/public/` |
| `/mnt/skills` | `backend/skills/` |
| `/mnt/user-data` | 会话根目录（仅当 workspace/uploads/outputs 同属该根时） |

补丁范围（`vfs_map.py`）：`builtins.open`、`os.open`，以及常见单路径
`os` 调用（`stat` / `listdir` / `mkdir` / `remove` 等）和双路径
（`rename` / `replace` / `link` / `symlink`）。

约束与坑：

- **只对 local 后端生效**。Docker 容器内这些前缀本身就是挂载点，不注入 shim。
- 未带 `user_id` + `conversation_id` 时不写入 `CHAT_AGENT_VFS_MAPPINGS`，local_vfs_shim 不会注入。
- 不改写无关路径（`/tmp`、相对路径、fd 整数）。
- 不覆盖 `pathlib` 里绕过 `os`/`open` 的实现、原生扩展、或其它解释器
  （Node / bash `cat /mnt/...` 仍只靠命令字符串替换）。
- 排障：在失败命令的环境里打印 `CHAT_AGENT_VFS_MAPPINGS` 与
  `PYTHONPATH` 是否含 `local_vfs_shim`；单测见
  `backend/tests/sandbox/test_local_vfs_shim.py`。

### 4.3 docker 后端

`docker` 后端会启动一次性容器执行命令，并绑定挂载：

- workspace：读写挂载到 `/mnt/user-data/workspace`
- uploads：只读挂载到 `/mnt/user-data/uploads`
- outputs：读写挂载到 `/mnt/user-data/outputs`
- custom skills：读写挂载到 `/mnt/skills/custom`
- public skills：只读挂载到 `/mnt/skills/public`

容器默认禁用网络，丢弃 Linux capabilities，启用 `no-new-privileges`，并设置 CPU、
内存、PID 和 `/tmp` tmpfs 限制。若配置为 `docker` 但 Docker daemon 不可用，
请求会直接失败并提示启动 Docker 或改用 `SANDBOX__BACKEND=local`，不会自动回退。

### 4.4 后端镜像内的 SVG 字体与 cairosvg

这套依赖只装在 `backend/Dockerfile` 打出的后端镜像里。应用代码不 `import cairosvg`，`pyproject.toml` / `uv.lock` 也不声明它。

| 镜像内容 | 作用 |
|---|---|
| `fontconfig`、`fonts-noto-cjk` | 提供 CJK 字形 |
| `libcairo2`，以及镜像构建时单独 `pip install cairosvg` | SVG→PNG 的 cairo 绑定；不进 lockfile |
| `COPY fonts/local.conf /etc/fonts/local.conf` | 把常见字体名指到已安装的 Noto CJK |

生成的 SVG 常写本机才有的字体名。容器里没有这些名字时，fontconfig 会落到 DejaVu（无 CJK 字形），中文变成豆腐块。`backend/fonts/local.conf` 用 `binding="strong"` **prepend**：

- → `Noto Sans CJK SC`：`PingFang SC` / `PingFang HK` / `PingFang TC`、`Microsoft YaHei`、`Microsoft YaHei UI`、`Hiragino Sans GB`、`Heiti SC`、`STHeiti`、`SimHei`、`SimSun`、`Source Han Sans SC`、`Source Han Sans CN`、`Noto Sans SC`
- → `Noto Sans Mono CJK SC`：`Consolas`、`Monaco`、`Menlo`、`SFMono-Regular`、`ui-monospace`、`Cascadia Code`、`JetBrains Mono`
- generic：`sans-serif` → `Noto Sans CJK SC`，`serif` → `Noto Serif CJK SC`，`monospace` → `Noto Sans Mono CJK SC`

文件末尾对**任意**字体请求再 append 上述三套 Noto。注释里的 `Inter` 没有单独一条 alias，靠这次 append 在字体缺失时仍能落到 CJK。

约束：

- 默认 `SANDBOX__BACKEND=local` 时，Shell 跟后端进程在同一环境。生产容器里能用到这些字体和 `cairosvg`。`make dev` 在开发机上跑，不会自动加载仓库里的 `local.conf`。
- `SANDBOX__BACKEND=docker` 用 `SANDBOX__IMAGE`（默认 `ubuntu:22.04`），镜像里没有这套字体，也没有 `cairosvg`。
- 聊天侧栏的 SVG / Mermaid 预览在浏览器里画，不读 `/etc/fonts/local.conf`。
- `diagram-design` 的 PNG 脚本是 `scripts/export_png.py`（Playwright 截图）。它不调用镜像里的 `cairosvg`。见 §2.2。

排障：容器内中文豆腐块时，在容器里执行 `fc-list : family | grep -i "Noto Sans CJK"`，并确认 `/etc/fonts/local.conf` 是镜像 COPY 进去的。改 `fonts/local.conf` 后要重建后端镜像。豆腐块缺的是字体配置；把 `cairosvg` 加进业务依赖解决不了。

## 5. 命令审计与常见阻断

`shell_exec` 进沙箱前有两层检查。工具参数只有 `command` 和 `timeout`，没有 `description`。看返回文本区分是哪一层：

| 返回开头 | 层 | 是否执行 |
|---|---|---|
| `Error: command is required` | 入参：`command` 缺失或 `""` | 否 |
| `Error: Command blocked: …` | `audit_command`（local 与 docker 都走） | 否，且没有 `structured_content` |
| `$ <原命令>` 下一行 `[blocked] …` | local 路径校验 `validate_local_command_paths` | 否；`structured_content.blocked` 为 true |

审计日志事件名是 `Sandbox audit`。`command` 只保留前 200 字符，`description` 恒为空（调用点不传）。

### 5.1 命令审计（两种后端）

实现：`shell_mcp/command_audit.py`，在 `ShellTool.execute` 里、创建 executor 之前调用。

输入检查的 `reason` 原文返回：

| 条件 | `reason` |
|---|---|
| 去掉空白后为空（全空白走这里；`""` 在上一层被拒） | `empty command` |
| 长度 **大于** 50000（正好 50000 放行） | `command too long` |
| 含空字节 | `null byte detected` |

其余命中高风险时，原因一律是 `security violation detected`，不回传命中了哪条规则。

高风险（先对空白折叠后的整段搜索，再对每个子命令做 `shlex` 拼接后重搜）：

- `rm -r…` 且结尾落在 `/`、`/*`、`~/`、`/home`、`/root`
- `dd if=`、`mkfs`、`cat /etc/shadow`
- 重定向写入 `/etc/`、`/usr/bin/`、`/bin/`、`/sbin/`，或 `~/.bashrc`、`.profile`、`.zshrc`、`.bash_profile`
- 管道到 `sh` / `bash`（`echo hello | sh`）
- 命令替换或反引号调用 `curl`、`wget`、`bash`、`sh`、`python`、`ruby`、`perl`、`base64`
- `base64 … -d … |`、读 `/proc/…/environ`、`LD_PRELOAD=` / `LD_LIBRARY_PATH=`、`/dev/tcp/`
- fork bomb 形态，以及 `while true … & … done`

单独的 `curl https://example.com` 放行。`ls | head` 也放行：`|` 不是审计分句符。

分句只认引号外的 `&&`、`||`、`;`。任一子命令为 block 则整段 block。引号或行尾反斜杠未闭合时不再拆分，整段交给 `shlex.split`；解析失败就 block。因此 `echo "hello` 也会得到 `security violation detected`。高风险扫描不看引号：`echo "cat /etc/shadow"` 同样 block。

中风险仍会执行。格式化输出末尾追加：

```text
⚠️ Warning: `<完整命令>` is a medium-risk command that may modify the runtime environment.
```

模式：`chmod 777`、`pip` / `pip3 install`、`apt` / `apt-get install`、`sudo` / `su`、`PATH=`。`npx … && npm install` 不在表里，为 pass。

### 5.2 local 路径校验

仅 `SANDBOX__BACKEND=local` 且本次请求有 `user_id` 与 `conversation_id`。Docker 不跑这层，§5.1 仍然生效。失败原因写在 `[blocked]` 后面。

| 原因前缀 | 何时 |
|---|---|
| `Unsafe file:// URL in command:` | 命令中任意 `file://` |
| `Access denied: path traversal detected` | token 里有 `..` 路径段。带 scheme 且不是 `file://` 的 URL 跳过这项 |
| `Unsafe working directory change in command:` | `cd` / `pushd`（含 `command` / `builtin` 包装，以及 `$(…)` / 反引号里出现这两个词） |
| `Unsafe absolute paths in command:` | 其余不在允许前缀里的绝对路径 |

`cd` / `pushd`：无目标、`cd -`、以 `$`、反引号或 `~` 开头，或不在下表「cwd」列的绝对路径，都会拒。无目标和 `cd -` 的文案是 `Unsafe working directory change in command: cd.`，不写出原来的目标。文案只提示 `Use paths under /mnt/user-data`，但 `/mnt/skills` 同样合法。

允许的绝对前缀：

| 前缀 | 作为 `cd` / `pushd` 目标 | 作为其它命令的路径参数 |
|---|---|---|
| `/mnt/user-data`、`/mnt/skills`（含 `public` / `custom`） | 允许 | 允许 |
| `/bin`、`/usr/bin`、`/usr/sbin`、`/sbin`、`/opt/homebrew/bin`、`/dev` | 不允许（`cd /usr/bin` 被拒） | 允许（`ls /bin`、`cat /dev/null`） |

`/etc`、`/tmp`、`/home`、`/usr/lib` 以及 `/opt` 下除 homebrew bin 以外的路径不在表内（`cat /etc/passwd`、`python /tmp/a.py`、`ls /usr/lib` 被拒）。

单独的参数 `/` 只对 `awk`、`cat`、`cp`、`du`、`find`、`grep`、`head`、`less`、`ln`、`ls`、`more`、`mv`、`rm`、`sed`、`tail`、`tar` 拦截（`ls /` 拒绝）。绝对路径正则要求 `/` 后面还有字符，所以 `echo /` 能通过这层。

扫描会跳过 heredoc 正文（`<<` / `<<-`，不含 `<<<`）和引号内部，但**单行**引号若本身就是绝对路径仍会查（`cat "/etc/passwd"` 拒绝）。多行引号内部不扫。`https://` 不算绝对路径。`cat <<EOF` 后接一行 `/etc/passwd` 再 `EOF`，路径层放行。

通过后才把虚拟路径换成物理路径执行，并把 stdout/stderr 里的物理路径掩回虚拟路径。

### 5.3 排障顺序

1. `Error: Command blocked` 查 §5.1；`[blocked]` 查 §5.2。Docker 上不会出现路径类 `[blocked]`。
2. `security violation detected` 不指名规则：对照高风险表，并检查引号是否闭合。
3. 宿主机路径（`/etc`、`/tmp`、仓库里的 `backend/data/...`）在 local 会被拒。改用 `/mnt/user-data/...` 或 `/mnt/skills/...`。
4. `agent_mode` 大于 0，否则默认不暴露 `file` / `shell`（工具 `exec`）。
5. Docker 后端要能连上 daemon，否则直接失败，不会退回 local。
6. 给用户看的产物写入 `/mnt/user-data/outputs/` 后再调用 `present_files`。
7. heredoc 里的路径被误伤时，核对 `virtual_paths.py` 是否把正文扫成了绝对路径。
8. local 下 Python `FileNotFoundError: /mnt/user-data/...`：核对 §4.2.1，确认 `CHAT_AGENT_VFS_MAPPINGS` 已注入且 `PYTHONPATH` 含 `local_vfs_shim`。
9. 容器内 SVG / PNG 中文是豆腐块：核对 §4.4，不要到浏览器预览里查字体。

## 6. 与附件 RAG 的关系

用户上传文件先进入 `uploads/`。普通对话模式会按附件类型走聊天附件链路和
RAG 上下文注入；Agent 模式则把上传文件作为 `/mnt/user-data/uploads/...`
虚拟路径提供给工具使用，文件读取、转换和产物生成由 Agent 通过 `file` 工具与
`shell_exec` 完成。

这意味着：

- 需要让 LLM 直接操作文件时，应使用 Agent 模式；
- 需要给用户展示最终结果时，应写入 `outputs/` 并调用 `present_files`；
- 不要把 `uploads/` 当作可写工作目录，派生文件应写到 `workspace/` 或 `outputs/`；
- 硬上限落盘文件默认在 `workspace/tool-results/`（如 `tavily_web_search-1.txt`），可用 `read_file` 分页回读。
- `uploads/`、`workspace/`、`outputs/` 里的图片不要用 `read_file`。需要模型看图时调用 `vision_analyze`，传入虚拟路径和问题。用户消息里已经附带的图片会作为 user 消息的图片 part 直接进主模型（主模型支持图片时），不必再调工具。
