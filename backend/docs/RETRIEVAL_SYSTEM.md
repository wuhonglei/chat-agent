# 检索系统说明（当前实现与规划边界）

> 状态：本文件描述当前已落地能力。独立 `/api/retrieval/*` 接口未在主应用注册。
> 最后核对：2026-12-20

## 1. 当前实现（现网）

对话里的「检索」走 `POST /api/chat/stream`，没有单独的检索 REST。入口需要登录（`Authorization: Bearer <JWT>`）。请求体用 `content_blocks`，不再使用顶层 `content` 字段。

### 1.1 调用链路

1. 前端 `POST /api/chat/stream`，body 至少包含 `conversation_id` 与 `content_blocks`。
2. `ChatService` 组装 `ChatOrchestrator`；编排器在同一轮里做记忆检索、附件上下文，再交给 `ChatSessionAgent`。
3. `ChatSessionAgent` 通过 `MCPClientManager`（`app/mcp/client.py`）按 LLM 工具名路由到 MCP Server。
4. 模型结合工具结果或附件上下文继续生成，SSE 持续返回 `content_block`，结束时 `done`。

MCP 配置键、模式列表与工具命名见 `MCP_CONFIG_ANALYSIS.md`。Agent 模式文件工具见 `VFS_AND_SANDBOX.md`。

### 1.2 当前可用的检索相关 MCP

默认暴露给模型的 Server（配置键，不是模块目录名）：

| 模式 | 与检索相关的默认 Server |
|------|-------------------------|
| 普通对话（`agent_mode=0`） | `tavily`（联网）、`context7`（文档/API）、`vision` |
| Agent 模式（`agent_mode>0`） | `tavily`、`context7`、`file` / `skill_manager` / `shell`、`vision` |

`code` 只在普通对话默认列表里。`zread` 出现在模式列表中，但内置 `mcp_servers` 没有对应 entry，未在 Nacos/环境补配置时不会连上。

LLM 可见工具名为 `{server}_{bare}`，例如 `tavily_web_search`；MCP 协议层仍是 `web_search`。

### 1.3 普通模式的会话附件 RAG

仅 `agent_mode=0`。编排器把当轮 `content_blocks` 与 `mentioned_blocks`（`@` 引用的附件）交给 `KbRagContextService`。历史消息里的附件不参与本轮 RAG。图片块跳过。

可注入的文本来源：独立 Markdown / 纯文本，以及 PDF / Excel / Word / PowerPoint 的派生 Markdown。

| 条件 | 行为 |
|------|------|
| `token_size <= short_doc_max_tokens`（默认 10000） | 注入全文，写入服务端 `kb_context` 块 |
| 超过阈值 | 若尚未建索引则按需分块 embedding，再按当前问题做 Top-K（`retrieval_top_k` 默认 8） |
| 查询文本为空、索引失败、embedding 为空或维度不匹配 | 跳过该附件，不让整轮失败 |

客户端不能自己塞 `kb_context` 块，请求校验会拒绝。上传阶段不再做分块 embedding。细节与排障见 `backend/README.md`「聊天附件链路」。

### 1.4 Agent 模式

`agent_mode>0` 时跳过附件 RAG，改为在用户提示词中注入 `<attachment_uploads>` 清单，由 `file_read_file` 等工具按需读取。PDF / Office 原件会被 `read_file` 拒绝，应读 `uploads/derived/` 下的 Markdown。

## 2. 当前未落地（仅规划）

以下能力在旧文档中可能出现，但不属于当前主应用可调用接口：

- `POST /api/retrieval/search`
- `GET /api/retrieval/health`
- `GET /api/retrieval/sources`
- `POST /api/chat`（非流式版本）

如需实现上述接口，应在 `app/main.py` 注册对应路由并补齐服务层与鉴权策略。

## 3. 推荐调用示例（当前可用）

```bash
curl -N -X POST "http://localhost:8000/api/chat/stream" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <JWT>" \
  -d '{
    "conversation_id": "your-conversation-id",
    "history_ids": [],
    "think_mode": false,
    "agent_mode": 0,
    "content_blocks": [
      {"id": "blk-1", "type": "text", "text": "帮我检索最新的 AI Agent 工程实践"}
    ]
  }'
```

该请求会由后端按需调用 MCP 工具（如 tavily / context7），并通过 SSE 持续返回结果。消息持久化与标题事件同样在该链路内处理。SSE 事件约定见 `backend/README.md`。

## 4. 技术栈口径（按当前实现）

- Web/API：FastAPI
- 对话编排：`ChatOrchestrator` + `ChatSessionAgent` + MCP 工具路由
- 数据库：PostgreSQL（含 pgvector；附件大文档检索用会话上传分块向量）
- MCP：fastmcp
