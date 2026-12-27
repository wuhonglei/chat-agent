# AI 助手会话交互说明（当前实现）

本文档描述前端会话相关的路由、状态与接口对接，按当前 `frontend/src` 与后端 `/api/conversation/*`、`/api/chat/*` 实现整理。

## 1. 路由

当前前端路由：

- `/`：重定向到 `/chat`
- `/chat`：欢迎页（空聊天页）
- `/chat/:conversationId`：具体会话页
- `/memories`：记忆管理页（账号菜单进入，见第 7 节）
- `/admin/bad-cases`：Bad Case 复核（需 `role=admin`）
- `/login`、`/login/wechat/callback`：登录相关页面
- `/markdown`：Markdown 示例页

## 2. 会话接口映射

前端在 `src/services/conversation.ts` 中统一调用以下接口（通过 `apiClient`，最终前缀为 `/api`）：

- 创建会话：`POST /api/conversation/register`
- 激活草稿：`PUT /api/conversation/activate/{conversationId}`
- 会话列表：`GET /api/conversation/list`
- 会话搜索：`GET /api/conversation/search`
- 会话详情：`GET /api/conversation/detail/{conversationId}`
- 更新会话：`PUT /api/conversation/update/{conversationId}`
- 置顶 / 取消置顶：`PUT /api/conversation/pin/{conversationId}`，body `{ pinned: boolean }`
- 删除会话：`DELETE /api/conversation/delete/{conversationId}`（后端会先 purge 该会话已发布站点，再删 conversation）
- 手动压缩：`POST /api/conversation/{conversationId}/compress`（前端超时 120s）

消息与流式接口在 `src/services/chat.ts`：

- 会话消息：`GET /api/conversation/{conversationId}/messages`（不传 `full_content`，走后端默认省略结构化 tool_result 正文；响应会剥离 `messageMetadata.llmRenderedText`，前端不要依赖该字段）
- 删除消息：`DELETE /api/message/delete/{messageId}`
- 更新助手消息反馈：`PUT /api/message/feedback/{messageId}`
- 流式聊天：`POST /api/chat/stream`（SSE；请求带 `language: navigator.language || "zh-CN"`）
- 断线续流：`POST /api/chat/stream/resume`（SSE；不带 `language`）
- 停止流式聊天：`POST /api/chat/stream/stop`
- 模型列表：`GET /api/chat/models`

### 2.1 会话列表分页

`conversationAPI.getConversations()` 接受 `limit` 和不透明的 `cursor`。首页不传
`cursor`，后续请求传上一页响应的 `nextCursor`：

```ts
const firstPage = await conversationAPI.getConversations({ limit: 20 });
const nextPage = await conversationAPI.getConversations({
  limit: firstPage.limit,
  cursor: firstPage.nextCursor,
});
```

后端响应的 `next_cursor`、`has_more` 会由 `apiClient` 转成 `nextCursor`、
`hasMore`。`loadConversations` 在无 cursor 时替换 Redux 列表，在有 cursor 时
追加并按会话 ID 去重；侧栏通过 `useConversationInfiniteScroll` 在
`hasMore=true` 时继续加载。游标由后端生成，前端不得解析、修改或替换为旧的
`offset` 参数。

首页响应会先放全部已置顶会话，再接一页未置顶会话，因此 `conversations.length` 可以大于 `limit`。`hasMore` / `nextCursor` 只针对未置顶页。契约见 `docs/会话管理.md`「置顶」。

### 2.2 会话搜索（侧栏 / ⌘K）

UI：`SearchModal`（`src/components/Layout/modals/SearchModal.tsx`）。入口在侧栏搜索按钮；快捷键 ⌘K（macOS）/ Ctrl+K（其它），在 `MainLayout` 注册。

```ts
await conversationAPI.searchConversations({
  q: keyword,
  limit: 20,
  cursor: nextCursor ?? undefined,
});
```

行为约定：

- 输入防抖 500ms；每页 `limit=20`，无限滚动用 `nextCursor` / `hasMore`
- 本地搜索历史：`localStorage` 键 `conversation-search-history:v1`，最多 20 条（仅首页结果写入，避免翻页重复）
- 结果展示 `matchType`（`title` / `user` / `assistant`）与 `snippet`；点击跳转对应会话
- 前端只传 `q` / `limit` / `cursor`。生产正文是 zhparser 全文检索，不是 JSON ILIKE；标题仍是子串。契约与索引见 `docs/会话管理.md`、`docs/CONVERSATION_SEARCH_OPTIMIZATION.md`

后端契约见 `docs/会话管理.md`「会话搜索」。

### 2.3 草稿会话

欢迎页 `useDraftConversation`：用户先上传附件时 `registerConversation({ isActive: false })`，避免空会话进侧栏；发送首条消息时 `activateConversation` 再跳转 `/chat/:id`。无草稿则直接 `registerConversation({ isActive: true })`。列表/搜索只返回 `is_active=true`。

### 2.4 会话压缩

侧栏菜单确认后 `dispatch(compressConversation(id))`。成功弹出 `CompressResultModal`，展示 `tokensBefore` → `tokensAfter`、`summarizedMessageCount` 与摘要 Markdown。聊天记录仍留在当前会话；压缩只影响后续模型上下文。进行中的对话后端返回 409。

### 2.5 问题导航时间轴

实现：`QuestionTimeline`（`src/pages/ChatPage/components/ChatMessage/components/QuestionTimeline`），挂在 `ChatMessageList` 滚动容器外侧。

- 从当前会话 `messages` 抽出全部 `role=user`，摘要取 TextBlock 拼接后截断 **20** 字；无文本则为「附件」
- 用户消息 DOM：`id="user-message-{message.id}"`（`UserMessage`）；点击平滑滚到该节点（距容器顶 12px）
- 当前项：滚动位置 + 80px 阈值内最后一条已越过的用户消息；滚动监听 `passive` + 100ms 节流
- **不渲染**：小屏（`useIsSmallScreen`）或用户消息少于 2 条

纯前端导航，无额外 API。

### 2.6 用户消息展开 / 收起

实现：`UserMessageDisplayContent`。文本区默认 `max-height: 400px`；内容溢出时显示「展开」，点开后显示「收起」。只影响聊天页展示，不改请求体或后端存储。

### 2.7 会话置顶

侧栏菜单「置顶 / 取消置顶」调用 `dispatch(pinConversation({ id, pinned }))`（`src/components/Layout/hooks.tsx`），对应 `conversationAPI.pinConversation`。成功后 Redux 用返回的 `ConversationInfo` 原地更新列表项和当前会话，不整表重拉。进行中的会话可以置顶；同一菜单里的「会话压缩」在 busy 时禁用，置顶不禁用。

分组在 `useConversionsProps`：

- `pinnedAt` 非空：归入「置顶」，按 `pinnedAt`、`id` 降序
- 其余：仍按 `lastMessageCreatedAt` 落入今天 / 更早等日期组

再次置顶会刷新 `pinnedAt`，该项回到置顶组最前。滚动加载只追加未置顶页，并用会话 ID 去重。

### 2.8 图片与模型选择

输入区已有图片附件，或当前会话消息里已有图片时（`hasImageContext`），模型下拉会禁用 `imageSupport=false` 的项。图片上传按钮另受当前模型 `imageSupport` 约束（`useModelImageSupport`；列表里找不到该 `modelId` 时按支持处理）。后端在本轮请求带图片块且所选模型不支持图片时返回 `400 当前模型不支持图片输入`。图片如何进模型见 `backend/docs/MCP_CONFIG_ANALYSIS.md`「图片分析」。

### 2.9 助手消息反馈

`chatAPI.updateMessageFeedback(messageId, value, details)` 支持 `like`、
`dislike` 和 `default`。`details` 可传多选理由与自由文本：

```ts
await chatAPI.updateMessageFeedback(messageId, "dislike", {
  reasons: ["回答不准确", "没有解决问题"],
  comment: "引用的版本已经过期",
});
```

后端对 `like` / `dislike` 采用部分更新语义：省略 `reasons` 或 `comment` 会保留
已有值；`value="default"` 会同时清空理由与评论。点踩会异步入 Bad Case 队列；取消点踩会 dismiss pending 条目（前端无需额外调用）。

## 3. SSE 协议与前端处理

### 3.1 后端消息格式

后端使用 `data:` 行返回 JSON（不使用 `event:` 行）。每条帧还带标准 `id:` 行（1-based 整数），由 Redis 版 `StreamRelay` 在转发时加上。JSON **没有** `seq` 字段：

```text
id: 1
data: {"type":"ack","data":{...}}

id: 4
data: {"type":"content_block","data":{"op":"append","block":{...}}}
```

前端在 `src/services/chat.ts` 中对每条事件做三步处理：

1. `JSON.parse(event.data)`
2. `camelcaseKeys(..., { deep: true })`
3. 把 `event.id` 解析为整数，写入 `lastEventId`（仅当解析结果 `> 0`）

因此后端蛇形字段（例如 `updated_at`、`message_metadata`）会变为前端驼峰字段（`updatedAt`、`messageMetadata`）。续流时，`streamWithSSE` 仅在 `lastEventId > 0` 时设置请求头 `Last-Event-ID`。后端 `_parse_last_event_id` 对缺失或无法解析的头按 `0` 处理。

### 3.2 事件类型（按典型时序）

`src/hooks/chat.ts` 中按 `type` 分发的事件如下：

1. `ack`
2. `refresh_conversation`
3. `title`（可选）
4. `content_block`
5. `done`
6. `error`

`content_block.data.op` 承载正文、思考与工具过程，支持：

- `append`
- `delta`
- `tool_delta`
- `finalize_round`
- `done`

历史文档中的 `mcp_tool_call`、`reasoning`、`content` 顶层事件已不是现网协议。

`done.data.iterationCheckpoint` 出现时，写入最后一条助手消息的 `messageMetadata.iterationCheckpoint`（`iterationsUsed` / `continueBudget`）。`AssistantMessage` 据此渲染「继续执行（追加 N 轮）」与「到此为止，生成总结」：

- 继续：`sendMessage({ content: "请继续执行剩余工作。" }, { taskAction: "continue" })`
- 总结：`sendMessage({ content: "到此为止，请基于已有内容生成总结。" }, { taskAction: "summarize" })`

检查点只在 Agent 模式触达本 turn 工具轮次上限时出现；刷新页面后仍可读 `messageMetadata`（后端落库）。

### 3.3 关键约束与坑点

- 前端通过 `type` 分发消息，不依赖 SSE `event` 字段。
- `content_block` 的 `op=done` 只表示内容块流结束；顶层 `done` 才表示本次消息流完成。
- 前端会记录最近消费的 SSE `id`（`lastEventId`）；页面恢复时若最后一条助手消息仍是 `pending`，会尝试 `POST /api/chat/stream/resume`。
- 从历史消息重建续流上下文时无法得知精确游标，`buildStreamResumeContextFromMessages` 把 `lastEventId` 设为 `0`，此时请求不带 `Last-Event-ID`，后端从流开头回放。
- 续流缓冲在 **Redis Stream**，可跨 worker / 进程共享（需 Redis 可达）。进程重启后，只要 Redis 里该助手消息的缓冲仍在 TTL 内，续流仍可用。
- 活跃流 TTL 默认 7200 秒（`CHAT_STREAM__SSE_STREAM_TTL_SECONDS`）；`close` 后默认 1800 秒（`CHAT_STREAM__SSE_STREAM_CLOSED_TTL_SECONDS`）。终态且 stream key 仍在时，续流会回放 `Last-Event-ID` 之后的剩余事件。meta 不存在，或终态且 stream key 已过期时，`has_stream` 为假，接口返回空 SSE。
- 传输错误会由 `fetch-event-source` 自动重试，当前指数退避参数在 `src/services/chat.ts`：最多 `8` 次，最长约 `60s`，基础间隔 `1000ms`。
- 用户点击停止时，前端调用 `POST /api/chat/stream/stop`；后端可能将助手消息保存为 `stopped`，并尽力保留停止前已聚合的内容块。

## 4. 典型交互流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant FE as 前端
    participant API as 后端

    U->>FE: 进入 /chat
    U->>FE: 点击新建对话
    FE->>API: POST /api/conversation/register
    API-->>FE: 返回 conversation id
    FE->>FE: 跳转 /chat/{conversationId}

    U->>FE: 发送消息
    FE->>API: POST /api/chat/stream
    API-->>FE: SSE ack + refresh_conversation + content_block + done

    U->>FE: 打开历史会话
    FE->>API: GET /api/conversation/{conversationId}/messages
    API-->>FE: 返回消息列表

    FE->>API: POST /api/chat/stream/resume（如最后助手消息仍 pending）
    API-->>FE: 返回 Last-Event-ID 之后的缓冲事件，或空 SSE

    U->>FE: 点击停止生成
    FE->>API: POST /api/chat/stream/stop
    API-->>FE: 返回 stopped=true
```

## 5. 鉴权与错误处理

- 受保护接口请求需带 `Authorization: Bearer <token>`；
- token 由登录接口响应头 `x-secret-token-info` 下发并在前端存储；
- 当接口返回 `401`（包括 SSE `onopen` 阶段），前端清理鉴权信息并跳转登录页。

## 6. 与旧文档差异

- 当前实现不使用 `/conversations` 风格路径，统一为 `/api/conversation/*`；
- 当前实现不再使用 `mcp_tool_call` / `reasoning` / `content` 顶层 SSE 事件，统一使用 `content_block`；
- 当前文档不再将 ChromaDB、Redis 作为前端会话能力依赖；
- 当前推荐的开发命令统一使用 `vp`（例如 `vp dev`、`vp build`）。

## 7. 记忆管理页（`/memories`）

实现：`src/pages/MemoriesPage` 包一层 `DataManage`；接口在 `profileAPI`
（`src/services/user.ts`）。后端契约见 `backend/docs/用户管理.md` 2.2。

- 入口：账号下拉「记忆管理」→ `navigate("/memories")`
- 空关键词：`GET /api/user/memories`，`page` / `pageSize`（默认 20）服务端分页
- 有关键词：回车后 `GET /api/user/memories/search?q=`（最长 200），**不再翻页**，表格总数取当次命中条数
- 筛选（状态 / 类型 / **类别** / 创建日期）与关键词一样，点「搜索」或回车才生效，不是输入即搜
- 状态标签：`生效` / `已合并` / `已取代` / `已归档`（缺省按生效）
- 类型标签：`普通` / `模式`（`pattern`）；模式可点开来源记忆
- 类别标签：`个人核心` / `偏好` / `兴趣` / `状态` / `知识` / `其他`（对应 `personal_core` … `misc`；缺省视为 `misc`）。聊天检索不传 `category`
- 关联记忆：当前页命中则直接展示，缺失再 `GET /api/user/memories/{id}`；已删显示占位文案
- 删除走确认框，`DELETE /api/user/memories/{id}`；列表最后一条删空时若 `page>1` 会回退一页

`apiClient` 会把响应蛇形字段转成 camelCase（`governanceStatus`、`synthesizedFrom` 等）。
聊天预注入 `ChatRequest.memories` **现网前端不发送**，见 `schema-for-backend-usage.md`。

## 8. 工作区预览与静态站发布

实现：`ProjectPreview`（`src/pages/ChatPage/components/BlockPreviewPanel/ProjectPreview/`）、`src/services/sites.ts`。后端契约见 `docs/web_app/webapp-publish-plan.md`。

- 打开面板时 `GET /api/sites/me`，用 `block.workspaceId`（conversation id）匹配本会话站点
- 存在 `outputs/app-dist`、`outputs/index.html`、已发布记录或当前选中可发布路径时，显示「文件 / 运行」与发布工具栏
- 发布：`POST /api/sites/`，可填自定义 slug；非法 400、占用 409，错误展示在表单上，**不静默改名**
- 已上线：复制 `site.url`、`POST /api/sites/{slug}/republish`、`DELETE /api/sites/{slug}`
- 运行预览：已发布 HTML iframe 走公网 URL（`getPublishedHtmlPreviewUrl`）；未发布且行数 ≥ 50 用 `srcDoc`
- 内置技能 `diagram-design` 的交付物走同一条 HTML 预览：单文件、内联 SVG。未发布 iframe 的 sandbox 是 `allow-scripts allow-forms allow-modals allow-popups allow-popups-to-escape-sandbox allow-downloads allow-presentation`（无 `allow-same-origin`）。字体来自页面里的 Google Fonts 样式表，由浏览器加载。助手消息里直接打开预览卡片时，路径要在 `outputs/` 下，且该轮 `present_files` 成功。加载、脚本和导出见 `backend/docs/VFS_AND_SANDBOX.md` §2.2
- 删除会话由后端 purge 站点；前端不必先调 unpublish

### 8.1 会话目录只读接口

侧栏文件树、单文件预览和打包下载都读 `GET /api/user_data/{conversation_id}/...`（`app/api/user_data.py`，`src/services/workspace.ts`）。这是登录用户自己的会话目录，不是 Agent 虚拟路径。

根目录是 `data/user_data/{user_id}/conversations/{conversation_id}/`，所以树的第一层是 `workspace/`、`uploads/`、`outputs/`。用户自定义 skill 在 `data/user_data/{user_id}/skills/`，不在这棵树里。`user_id` 只来自 JWT，路径里不能换别人。`user_id` 与 `conversation_id` 都必须匹配 `^[A-Za-z0-9_\-]+$`，否则 400。接口不查 `conversations` 表；列出根目录或下载时，目录不存在会先创建再返回。

| 方法 | 作用 | 成功体 |
|---|---|---|
| `GET /files` | 一层目录 | `ApiResponse`，`data.treeData` |
| `GET /file?path=` | 读单个已存在文件 | 原始字节（`FileResponse`），不是 `ApiResponse` |
| `GET /download` | 把会话目录打成 zip | `application/zip`，文件名 `{conversation_id}.zip` |

三个接口都要 `Authorization: Bearer`。没有令牌时 401，`msg` 为 `缺少认证令牌`。业务错误同样是 `{code, msg, data}`（全局异常处理器）。

`/files` 查询参数：

- `path`：相对会话根的目录，默认 `""`。绝对路径、`..`、以及片段 `.git` / `.ssh` / `.aws` / `.cursor` / `__pycache__` / `.env`（大小写不敏感）返回 400。
- `depth`：只允许 `1`。其它值在参数校验阶段 422，客户端应按 `path` 逐级展开。
- `include_ignored`：默认 `false`。为 false 时，列目录会跳过名为 `node_modules`、`.next`、`.git`、`.turbo`、`.cache`、`.local`、`Library`、`.vite-plus`、`.DS_Store` 的**子目录**。同名文件（例如 `.DS_Store`）仍会出现。开关只影响「要不要列出这个名字」，不拒绝 `path`。因此 `path=node_modules` 在目录存在时仍返回 200，里面的包文件也会列出来。`.git` 例外：它同时在路径黑名单里，作为 `path` 一律 400。

目录节点带 `nodeType=dir`、相对会话根的 `path`、`hasChildren`，`children` 固定为空数组。文件节点没有 `children`。同层先目录、再按文件名小写排序。`updatedAt` 是会话根目录的 mtime（UTC ISO），不是 `path` 指向的子目录。`hasChildren` 在忽略目录被跳过之后计算：一个里面只剩 `node_modules` 的目录会被当成空目录。

前端只在加载根目录时丢掉 `hasChildren=false` 的目录（`filterEmptyDirectories`）。展开子目录不再做这层过滤。文件树走 `apiClient`，查询参数会转成 snake_case，响应字段会转成 camelCase（`treeData`、`hasChildren`）。

`/file` 与 `/download` 的成功响应不是 JSON，所以前端用裸 `axios`，不走 `apiClient` 的拆包。失败时仍是 JSON，预览侧用 `extractWorkspaceFileError` 读 `msg`。`/file` 缺少 `path`、目标不是文件，分别是 422 和 404（`文件不存在`）。MIME 用标准库按文件名猜测，猜不到就是 `application/octet-stream`。服务端不对这次读取做体积截断。

`/download` 打包会话根下全部文件，包含 `uploads/` 与 `outputs/`，不只是 `workspace/`。默认在遍历时剪掉上面那些重目录，所以 zip 里没有 `node_modules` 的内容（和「直接把 `path` 指到该目录再列文件」不同）。一个文件都没有时，zip 里只有 `README.txt`（内容 `Workspace is empty.\n`）。当前下载按钮不传 `include_ignored`。

```bash
curl -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8000/api/user_data/${CONV_ID}/files?path=workspace&depth=1"
```

工作区文件预览按扩展名分流（`ProjectPreview/utils/index.ts`、`FilePreviewContent.tsx`），与聊天附件预览不是同一条路径：

| 扩展名 | 展示 |
|---|---|
| `.xlsx` / `.xls` | SheetJS 多 sheet 表格 |
| `.png` `.jpg` `.jpeg` `.gif` `.webp` `.ico` | 图片；加载失败文案「图片加载失败」 |
| `.svg` | 预览 / 源码切换；预览是 SVG data URL |
| `.mmd` / `.mermaid` | `mermaid` 渲染 SVG（`securityLevel: "strict"`）；语法无效显示错误，可切源码 |
| `.html` | 见上面的运行预览规则 |
| 其它文本 | 源码高亮；已知二进制扩展名走二进制占位，不按文本打开 |

侧栏标题栏有全屏按钮（`FullscreenPreviewButton`），切换 `ChangePreviewFullscreen`，不新开路由。
