# Chat Agent Backend

后端服务基于 FastAPI，负责认证、会话管理、流式聊天、MCP 工具编排与数据持久化。

## 当前能力

- 聊天流式接口：`POST /api/chat/stream`
- 聊天续流接口：`POST /api/chat/stream/resume`
- 聊天模型列表：`GET /api/chat/models`
- 会话管理：创建 / 激活草稿 / 列表 / 详情 / 更新 / 删除 / 手动压缩
- 用户认证：短信登录、微信登录、JWT 鉴权
- MCP 工具：Context7、天气、联网搜索、代码执行、时间
- 用户能力：用户信息、用户记忆、头像上传
- 静态站发布：`/api/sites` + MCP `publish_site`（快照到 `data/sites/{slug}`，由 `sites` nginx 按 Host 提供）

## 技术栈

- Python 3.10+
- FastAPI + Uvicorn
- SQLModel + Alembic
- PostgreSQL（pgvector）
- Redis（SSE 续传缓冲 + turn 幂等）
- fastmcp
- OpenAI 兼容模型调用

## 目录结构（当前）

```text
backend/
├── app/
│   ├── api/                    # 路由层
│   ├── agents/                 # Agent 编排
│   ├── core/                   # 配置、DB、JWT
│   ├── mcp/                    # MCP 管理与服务器
│   ├── middleware/             # 中间件
│   ├── models/                 # SQLModel 模型
│   ├── schemas/                # Pydantic 模型
│   ├── services/               # 业务服务层
│   ├── prompts/
│   └── main.py
├── alembic/
├── docs/
├── tests/
├── Makefile
├── Dockerfile
├── pyproject.toml
└── uv.lock
```

## 本地开发

### 1) 安装依赖

```bash
uv sync --extra dev --group dev
```

### 2) 配置环境变量

```bash
cp .env.example .env
```

> 可选：若使用 Nacos，按 `.env` 配置连接信息；若本地直连数据库，建议设置 `DATABASE__HOST=localhost`。
>
> Nacos gRPC 相关环境变量（可选）：`NACOS_GRPC_TIMEOUT_MS`（默认 5000）、`NACOS_GRPC_PORT_OFFSET`（默认 1000）、`NACOS_GRPC_KEEPALIVE_MS`（默认 180000，过短易触发 `too_many_pings`）。生产启动见 `start.sh`：**不要**对 Gunicorn 使用 `--preload`（与 Nacos gRPC 不兼容）。
>
> **本地开发隧道**：`make dev` 会先跑 `nacos-tunnel`（`Makefile`），把本机 `8848` / `9848` SSH 转到远程 Nacos。已有进程监听 8848 则跳过。只需隧道时执行 `make nacos-tunnel`。SDK 登录已打补丁走 v3（密码在请求体，不进 URL / Nacos access_log）。完全离线可设 `NACOS_SKIP_LOAD=1`，但 `.env` 必须自备全部必填配置。

### 3) 启动开发服务

```bash
make dev
```

服务地址：`http://localhost:8000`
OpenAPI：`http://localhost:8000/docs`

## 数据库迁移

```bash
# 执行迁移
make migrate

# 查看当前版本
uv run alembic current

# 查看历史
uv run alembic history
```

> 提示：首次空库场景下，可先让应用建表后再 `alembic stamp head`，具体见根目录 `AGENTS.md`。

## 常用命令

```bash
make help
make dev
make start
make lint
make check
make test
```

## API 路由（当前实现）

- 认证：`/api/auth/*`
- 聊天：`/api/chat/stream`、`/api/chat/stream/resume`、`/api/chat/models`
- 会话：`/api/conversation/*`
- 消息：`/api/message/delete/{message_id}`、`/api/message/feedback/{message_id}`
- 用户：`/api/user/*`
- 文件：`/api/file/*`
- 静态站：`POST /api/sites/`、`POST /api/sites/{slug}/republish`、`GET /api/sites/me`、`DELETE /api/sites/{slug}`
- 健康：`/api/health/*`
- 代码执行：`/api/code/*`

## 聊天附件链路（近期高频）

### 1) 上传与预览接口

- 上传附件：`POST /api/file/upload`（需要登录）
- 预览附件：`GET /api/file/preview/{user_id}/{storage_key}`（无需登录；依赖 `storage_key` 不可猜测）

上传成功后返回 `AttachmentBlock`：
- 图片返回 `ImageBlock`
- PDF / Excel / Word / PowerPoint 分别返回 `PdfBlock` / `ExcelBlock` / `DocxBlock` / `PptxBlock`，并在 `markdown` 中携带同源 Markdown 预览信息
- Markdown（`.md` / `.markdown` / `text/markdown`）返回独立 `MarkdownBlock`
- 纯文本 / 代码文件返回 `TextFileBlock`

预览 URL 统一为：`/api/file/preview/{user_id}/{storage_key}`。当前 `storage_key` 使用会话级 v4 布局：

```text
{conversation_id}/{display_name}
{conversation_id}/derived/{stem}.md
```

真实落盘位置位于 `data/user_data/{user_id}/conversations/{conversation_id}/uploads/`，其中 `derived/` 保存 PDF、Excel、Word、PowerPoint 转出的 Markdown。

### 2) 文件类型与限制

- 单文件大小上限：`10MB`
- 图片：`JPEG / PNG / GIF / WebP`
- PDF：`application/pdf`
- Excel：`.xlsx`
- Word：`.docx`
- PowerPoint：`.pptx`
- Markdown：`.md` / `.markdown` / `text/markdown`，内容必须是 UTF-8 文本
- 纯文本 / 代码文件：支持 `.csv`、`.tsv`、`.txt`、`.log`、`.py`、`.js`、`.ts`、`.tsx`、`.vue`、`.sql`、`.go` 等扩展名，内容必须是 UTF-8
- 图片会在服务端按最长边 `2048px` 等比缩放（超限时），并重新编码后落盘
- PDF 校验文件头 `%PDF-`；xlsx/docx/pptx 校验 OOXML 魔数 `PK\x03\x04`，再执行 MinerU -> Markdown 转换

### 3) 文档 -> Markdown 转换策略

`MinerUMarkdownConverter` 通过 MinerU SaaS（`mineru.net`）批量解析接口统一转换 PDF、Excel、Word、PowerPoint：

1. 申请预签名上传 URL
2. PUT 上传本地文件
3. 轮询任务状态
4. 下载结果 ZIP，写入 `derived/{stem}.md`，图片合并到 `derived/images/`

关键配置位于 `settings.mineru`（Nacos `mineru` 对象）：
- `enabled`
- `api_url`
- `api_key`
- `model_version`
- `poll_interval_seconds`
- `poll_timeout_seconds`

### 4) 附件安全约束

- 真实落盘文件名使用 UUID，避免用户可控路径
- `preview` 允许会话根文件（含 pdf/xlsx/docx/pptx）、`derived/*.md` 与 `derived/images/*`（jpg/jpeg/png/gif/webp）
- `user_id` 与路径边界会做校验，非法请求统一返回 404
- 展示名仅用于 UI，服务端会做安全清洗（去路径、非法字符、长度限制）

### 5) 附件 token_size 与按需 RAG（agent_mode=0）

上传阶段：

- 文档转 Markdown / 文本落盘后，计算并写入 `token_size`（派生 md 写在 `markdown.token_size`）
- **不再**在上传时做分块 embedding

问答阶段（仅 `agent_mode=0`，且只看**当前轮** `content_blocks`）：

- `token_size <= short_doc_max_tokens`：直接注入完整 md/文本
- `token_size > short_doc_max_tokens`：若 DB 尚无向量则按需分块 embedding，再对该附件做 Top-K 检索
- 历史消息中的附件不参与本轮 RAG；`agent_mode>0` 改为注入 `attachment_uploads` 清单，由文件工具按需读取

### 6) 普通模式 RAG 与 Agent 附件清单

- `agent_mode=0`：后端从当前轮附件（若有）或历史用户消息附件收集 `content_id`，通过 `KbRagContextService` 构建 `<attachment_context>`。
- `agent_mode>0`：后端跳过附件 RAG，改为在用户提示词中注入 `<attachment_uploads>` 清单，包含 `name`、`type`、`virtual_path`、`file_size`、`uploaded_this_turn`。PDF / Excel / Word / PowerPoint 还会附带派生 Markdown 的 `virtual_path`。`read_file` 会拒绝这些原件（`.pdf` / `.xlsx` / `.docx` / `.pptx`），应改读 `uploads/derived/` 下的 Markdown。

### 7) 常见排障

- `400 仅支持 ...` / `不支持的文本文件类型`：文件类型不在允许列表
- `400 ...不能超过 10MB`：超出大小限制
- `400 PDF/Word/PowerPoint 文件无效或已损坏`：文件头校验失败
- `502 MinerU 转换失败`：检查 Nacos `mineru.api_key`、外部服务可用性和轮询超时配置

---

## 代码执行（Piston）

HTTP 与 MCP 工具都走 `pyston.PystonClient`。配置键是 `mcp.mcp_servers.code`，Piston 地址在 `env.piston_base_url`。键名不是 `code-exec-mcp`。

内置默认的 `code` 条目只有模块路径，`env` 为空。不补上 `piston_base_url` 时，两条入口都会失败，失败方式不同（见下方排障）。

```yaml
mcp:
  mcp_servers:
    code:
      env:
        piston_base_url: "http://piston:2000"
```

加载细节见 `docs/MCP_CONFIG_ANALYSIS.md` 的「代码执行」。

### HTTP：`POST /api/code/execute`

路由没有登录依赖。请求体两个字段都必填，没有默认值：

- `code: string`
- `language: "python" | "javascript" | "typescript"`

服务端写死 `version="*"`、`stdin=""`、`run_timeout=30000`（毫秒）。请求体里不能改超时或传入 stdin。

响应是 `ApiResponse[CodeExecResponse]`：`language`、`version`、`run`，以及 Piston 返回了编译阶段时才有的 `compile`。每个阶段含 `stdout`、`stderr`、`output`、`code`、`signal`。

```bash
curl -X POST "http://localhost:8000/api/code/execute" \
  -H "Content-Type: application/json" \
  -d '{
    "language": "python",
    "code": "print(1 + 2)"
  }'
```

`settings.mcp.mcp_servers["code"]` 不存在，或该条目的 `env` 里没有 `piston_base_url` 时，处理函数抛出未捕获的 `KeyError`。全局异常处理返回 HTTP 500，正文 `code=500`、`msg=服务器内部错误，请稍后重试`。

### MCP 工具：普通对话里的 `code_execute_code`

LLM 名是 `code_execute_code`（server `code`，bare `execute_code`）。默认只在 `normal_mode_servers`。Agent 模式的默认列表没有 `code`，那边的计算走 `shell_exec`。

| 参数 | 默认 | 说明 |
|---|---|---|
| `code` | 必填 | 要执行的源码 |
| `language` | `python` | `python` / `javascript` / `typescript` |
| `stdin` | `""` | 标准输入 |
| `version` | `*` | 语言版本，`*` 表示 Piston 上的最新版本 |
| `run_timeout` | `3000` | 运行阶段超时，单位毫秒。与 HTTP 的 30000 不是同一个数 |

`list_runtimes` 在 `code_exec_mcp/server.py` 加载时被 `mcp.disable`，工具列表里没有它，也没有 `code_list_runtimes`。

工具描述写给模型的沙箱限制：

- 要用 `print` 或等价方式把结果打出来。没有 stdout/stderr 时，`format_results` 给模型的文本是「（无输出）」。
- 不支持 `pip` / `npm install`，也不支持出站网络。违反时常见终止信号是 `SIGKILL`。被杀掉的 `import` 不要原样再调一次。
- 不能直接跑 HTML。

### 排障

- 启动日志出现 `Failed to register MCP Server` 且 `server_name=code`：`configure()` 没拿到 `piston_base_url`（`KeyError: Missing MCP server env key: 'piston_base_url'`）。进程仍会起来，聊天里没有 `code_execute_code`。HTTP 随后会 500。
- 输出为空：代码没有 `print` / `console.log`。
- 编译或运行失败：看 `stderr` 和 `signal`。
- 地址写在 `code-exec-mcp` 或 `weather-mcp` 这类旧后缀上不会生效。现网 server 键是 `code`、`weather`、`tavily` 等短名。

---

## 聊天流式事件约定（/api/chat/stream）

SSE 数据格式统一为：

```text
id: 1
data: {"type":"<event_type>","data":{...}}
```

`id` 由 Redis 版 `StreamRelay` 分配（1-based），客户端通过请求头 `Last-Event-ID` 续传。续流请求示例：

```http
POST /api/chat/stream/resume
Last-Event-ID: 12

{"assistant_message_id":"assistant-message-id"}
```

客户端通过 `Last-Event-ID` 请求头传递最近消费的 `seq`。

当前事件类型：

- `ack`：用户/助手消息占位已创建
- `refresh_conversation`：会话元信息更新
- `title`：会话标题生成完成
- `content_block`：内容块流式增量（`append` / `delta` / `tool_delta` / `finalize_round` / `done`）
- `done`：本轮结束（内容长度、推理长度、工具调用次数、更新时间；Agent 触达轮次上限时含 `iteration_checkpoint`）
- `error`：本轮失败

续流缓冲与 `client_turn_id` 幂等缓存均存储在 Redis，可跨 worker 共享；依赖 Redis TTL（活跃默认 2h，close 后默认 30min）。多 worker 部署需保证 Redis 可达。`stop` 通过 Redis meta `status=stopped` 跨 worker 生效（同 worker 仍有本地 task cancel 快路径）。

## 模型列表与图片输入约束

前端模型选择来自 `GET /api/chat/models`，该接口返回 `text_generation` 场景（`default_model` + `alternatives`）的脱敏模型信息：

- `model_id`：模型引用 `provider/model_name`（如 `dashscope/kimi-k2.6`），聊天请求中的 `model_id` 使用该值
- `title` / `description`：前端展示文案
- `image_support`：是否支持图片输入（由模型 `capabilities` 是否含 `image` 推导）

模型配置采用 `models.providers`（按供应商聚合）+ `models.scenarios`（场景选模）两层结构，必须包含 `text_generation` / `title_generation` / `summarization` / `vision` 场景。`vision` 场景引用的模型必须具备 `image` 能力，否则进程无法启动；它只在主模型**不支持图片**时给 `vision_analyze` 兜底。主模型 `image_support=true` 时，该工具只把已校验图片挂进当轮 tool 消息，不调用 `vision` 场景。聊天请求 `model_id` 为空或无法解析时回退 `text_generation` 的默认模型；当请求携带图片块且所选模型 `image_support=false` 时，`POST /api/chat/stream` 会返回 `400 当前模型不支持图片输入`。取图、SSRF 与历史不回放像素的约定见 `docs/MCP_CONFIG_ANALYSIS.md`「图片分析」。

## 静态站发布（近期落地）

Agent 把 Vite SPA 拷到 `outputs/app-dist/`（或单页 `outputs/index.html`）后，可发布到 `{slug}.apps.wuhonglei.cn`。

- REST：`/api/sites`（见上）；MCP：`publish_site`（**无 slug 参数**，服务端按会话标题生成或复用）
- 快照目录：`backend/data/sites/{slug}/{version}/`，`current` 相对软链指向当前版本；nginx 容器 `sites` 只读挂这一棵树
- 删除会话会 purge 对应站点（否则 FK 失败，且公网 URL 成孤儿站）
- 配额默认：单站 50MB、每用户同时上线 20 站、TTL 30 天（`settings.sites`）

运维与排障见 `docs/web_app/webapp-publish-plan.md` 文首「现网实现摘要」。

## Docker 运行

通常从项目根目录使用 `docker compose` 启动（postgres / backend / frontend / **sites** / evaluator）。`sites` 映射宿主机 `8080→80`，健康检查是 `pidof nginx`（无 Host 的 HTTP 探活会打到 default_server 404）。

后端镜像额外安装 `fontconfig`、`fonts-noto-cjk`、`libcairo2`，把 `backend/fonts/local.conf` 拷到 `/etc/fonts/local.conf`，并单独 `pip install cairosvg`（不在 `uv.lock`，应用代码也不引用）。这只影响镜像内进程的 SVG 字体回退；默认 local 沙箱走这套环境，Docker 沙箱镜像（默认 `ubuntu:22.04`）和浏览器预览都不走它。细节见 `backend/docs/VFS_AND_SANDBOX.md` 第 4.4 节。

```bash
docker compose up -d --build
```
