# 模型配置

> **状态：`providers` + `scenarios` 已落地。** 文首「现网实现摘要」以源码为准。从「历史问题分析」起是改造前的对照稿（当时每个模型各写一份 `api_key` / `api_base`），不要按那一节去配 Nacos。其中的 key 片段是占位，不是可用凭证。

## 现网实现摘要

核对：`backend/app/schemas/config.py`（`ModelsConfig`、`ProviderConfig`、`ScenarioConfig`、`ProviderModelMeta`）、`backend/app/services/base_service/model_resolver.py`、`backend/app/core/config.py` 的 `validate_models_config`、`backend/app/api/chat.py`、`backend/app/api/models.py`。

### 意图

同一供应商的 `base_url` 与 `api_key` 只配一次。场景用 `provider/model_name` 引用选默认模型。对话里能选的模型是 `text_generation` 的默认模型加上 `alternatives`。运行时 `LLMConfig` 由 `ModelResolver` 拼出来。

`embedding_model` 是 Settings 上的独立字段，不走 `models.scenarios`。

### 配置形状

Nacos（或能被 Settings 解析的配置源）里的 `models` 块：

```yaml
models:
  providers:
    example:
      base_url: https://example.invalid/v1
      api_key: "<from-secret-store>"
      models:
        demo-model:
          name: Demo
          description: 可选说明
          context_limit: 128000
          # max_output_tokens: 4096   # 省略则按 context_limit 推断
          capabilities: [text, image] # 缺省只有 text
  scenarios:
    text_generation:
      default_model: example/demo-model
      alternatives: []
    title_generation:
      default_model: example/demo-model
    summarization:
      default_model: example/demo-model
    vision:
      default_model: example/demo-model
```

约束：

- 引用格式是 `provider_name/model_key`。只按第一个 `/` 切开。`model_key` 必须是该 provider 下 `models` 的键，解析后的 `model_name` 就是这个键。
- `context_limit` 必填且大于 0。`capabilities` 只允许 `text` 与 `image`，缺省 `["text"]`。
- `ProviderConfig.options` 目前没有读取方。超时和重试写在这里不会进 OpenAI 客户端。
- 密钥留在 Nacos。不要把真实 key 写进仓库文档。

### 启动校验

`Settings` 构造时调用 `validate_models_config`。失败则进程起不来。

| 检查 | 范围 |
|------|------|
| 场景必须存在 | `text_generation`、`title_generation`、`summarization`、`vision` |
| 引用可解析 | 所有场景的 `default_model` 与 `alternatives`：两侧都非空的 `provider/model_key`，provider 与模型都存在 |
| 必须含 `image` | 仅 `vision` 的默认模型与 alternatives |

`judge` 和 `subagent_execution` 不是启动必填。缺了不会在启动时报错。

### 谁读哪个场景

`resolve_scenario` 只解析该场景的 `default_model`。`alternatives` 不会在调用失败时自动换模。

| 场景 | 调用点 | 行为 |
|------|--------|------|
| `text_generation` | 聊天 `model_id` 为空或解析失败时的回退；`GET /api/chat/models`；健康检查 `probe_llm`（对该模型的 `base_url` 调 `models.list()`） | 列表顺序是 default 在前，再接 alternatives，重复引用去掉 |
| `title_generation` | `ChatService` 生成标题 | 只用 default |
| `summarization` | 会话手动压缩，以及 `context_summary_service` | 只用 default |
| `vision` | `ask_vision_model`（主模型不支持图片时，`vision_analyze` 的兜底） | 取图与分流见 `backend/docs/MCP_CONFIG_ANALYSIS.md` §4.5 |
| `subagent_execution` | `resolve_subagent_llm`（`subagent.scenario` 默认这个名字） | 场景不存在或解析失败时用父对话模型 |
| `judge` | `judge_llm_caller`（`eval_worker.judge_model_scenario` 默认 `judge`） | 启动不校验场景是否存在，也不要求 `image`。见 `backend/docs/EVAL_OPS.md` |

### 对话选模

- `GET /api/chat/models` 需要登录。响应只有 `model_id`、`title`、`description`、`image_support`，没有密钥和 `base_url`。前端 axios 把 snake_case 转成 camelCase（`imageSupport`）。
- `image_support` 为真，当且仅当 `capabilities` 含 `image`。
- `POST /api/chat/stream` 的 `model_id` 使用同一个引用。空字符串，或 `ModelResolverError`（没有 `/`、未知 provider、未知模型），会打 warning 后改用 `text_generation` 的默认模型，不返回 400。
- 请求的 `content_blocks` 里有 `type=image`，并且解析之后的模型 `image_support` 为假，才返回 `400`，`detail` 为 `当前模型不支持图片输入`。一个无法解析的 `model_id` 再带图片时，看的是默认模型能不能看图。
- 前端在模型列表里还找不到当前 `modelId` 时，`useModelImageSupport` 把图片能力当成 `true`。列表返回后，已有图片上下文的会话会禁用 `imageSupport=false` 的选项；对当前不支持图片的模型上传，会提示先切换模型。

### 输出 token 预留

省略 `max_output_tokens` 时按 `context_limit` 推断（`infer_max_output_tokens`）：

| `context_limit` | 推断值 |
|-----------------|--------|
| ≤ 4096 | `max(512, limit / 4)` |
| ≤ 8192 | `max(1024, limit / 4)` |
| ≤ 32768 | 4096 |
| ≤ 131072 | 8192（128000 落在这一档） |
| ≤ 262144 | 16384 |
| ≤ 1048576 | 32768 |
| 更大 | 65536 |

写了 `max_output_tokens` 就用配置值，不再推断。

### 热更新与缓存

模型列表走进程内 L1：namespace `models`，key `global`，TTL 300 秒（`backend/app/core/local_cache.py`）。`reload_settings()` 只清当前进程的这份缓存。其它 worker 要等自己重载，或等 TTL。已经解析进 `LLMConfig` 的对话请求沿用当时的密钥；下一次 `resolve_model_ref` / `resolve_scenario` 读的是新的 Settings。

Shell 生图另读 `models.providers.dashscope.api_key`，在每条命令执行时注入 `DASHSCOPE_API_KEY`。没有这个 provider，或 key 为空、不是字符串，不会清掉进程里已经存在的同名环境变量。细节见 `backend/docs/VFS_AND_SANDBOX.md`。

### 常见启动失败

| 异常文案 | 原因 |
|----------|------|
| `models.scenarios 必须包含 '...'` | 四个必填场景缺一 |
| `模型引用非法` | 引用里没有 `/`，或 `/` 某一侧为空 |
| `引用了不存在的 provider` / `下不存在的模型` | 名字和 `providers.*.models` 的键不一致 |
| `vision 引用的模型必须支持图片输入` | `vision` 的 default 或 alternatives 的 `capabilities` 没有 `image` |
| `context_limit` 校验失败 | 某个模型元数据缺 `context_limit`，或值不是正整数 |

---

## 历史问题分析

> 基于 Hermes Agent 和 OpenCode 配置架构的对比分析。下面的目录和章节描述的是改造前的问题，不是当前配置格式。

## 目录

- [1. 问题概述](#1-问题概述)
- [2. 缺少 Provider 抽象](#2-缺少-provider-抽象)
- [3. 配置重复（6处）](#3-配置重复6处)
- [4. 缺少调优参数](#4-缺少调优参数)
- [5. 改进方案](#5-改进方案)
- [6. 迁移步骤](#6-迁移步骤)

---

## 1. 问题概述

改造前的配置存在以下三个主要问题（现网已是 `providers` + `scenarios`，见文首摘要）：

| 问题 | 严重程度 | 影响范围 |
|------|----------|----------|
| 缺少 Provider 抽象 | 🔴 高 | 架构设计、可维护性 |
| 配置重复（6处） | 🟡 中 | 代码整洁性、维护成本 |
| 缺少调优参数 | 🟢 低 | 模型行为控制 |

---

## 2. 缺少 Provider 抽象

### 2.1 问题描述

当前配置直接在每个模型中硬编码 `api_key` 和 `api_base`，没有引入 Provider 的概念来聚合这些公共配置。

### 2.2 对比分析

#### OpenCode 的实现（推荐）

```jsonc
{
  "provider": {
    "deepseek": {
      "name": "DeepSeek",
      "api": "openai",
      "options": {
        "apiKey": "***",
        "baseURL": "https://api.deepseek.com"
      },
      "models": {
        "deepseek-v4-pro": { "name": "DeepSeek V4 Pro" },
        "deepseek-v4-flash": { "name": "DeepSeek V4 Flash" }
      }
    }
  },
  "model": "deepseek/deepseek-v4-pro"  // 引用格式：provider/model
}
```

#### Hermes Agent 的实现

```yaml
# config.yaml - 只配置模型名和 provider
model:
  default: mimo-v2.5-pro
  provider: xiaomi
  base_url: https://token-plan-cn.xiaomimimo.com/v1

# .env - API Keys 独立管理
XIAOMI_API_KEY=***
```

#### 改造前的配置（问题示例，不要照抄）

```yaml
# ❌ 每个模型重复 api_key + api_base
deepseek-v4-flash:
  api_key: "sk-f8c...4414"
  api_base: "https://api.deepseek.com/v1"
  model_name: "deepseek-v4-flash"

deepseek-v4-pro:
  api_key: "sk-f8c...4414"          # 重复
  api_base: "https://api.deepseek.com/v1"  # 重复
  model_name: "deepseek-v4-pro"
```

### 2.3 影响分析

| 影响维度 | 描述 |
|----------|------|
| **可维护性** | 修改 API Key 需要改动多个位置 |
| **一致性** | 容易出现不同模型配置不一致的情况 |
| **扩展性** | 新增模型需要复制粘贴大量配置 |
| **安全性** | API Key 分散在多处，难以统一管理 |

---

## 3. 配置重复（6处）

### 3.1 重复位置清单

| 序号 | 配置项 | 重复内容 | 出现次数 |
|------|--------|----------|----------|
| 1 | `model_map.default` | `api_key` + `api_base` (dashscope) | - |
| 2 | `model_map.glm-5.1` | `api_key` + `api_base` (dashscope) | - |
| 3 | `model_map.qwen3.6-plus` | `api_key` + `api_base` (dashscope) | - |
| 4 | `model_map.qwen3.7-max` | `api_key` + `api_base` (dashscope) | - |
| 5 | `model_map.deepseek-v4-flash` | `api_key` + `api_base` (deepseek) | - |
| 6 | `model_map.deepseek-v4-pro` | `api_key` + `api_base` (deepseek) | - |
| 7 | `title_model` | `api_key` + `api_base` (dashscope) | - |
| 8 | `embedding_model` | `api_key` + `api_base` (dashscope) | - |
| 9 | `summarizer_model` | `api_key` + `api_base` (dashscope) | - |

**总计**：9 处配置中有 6 处重复（dashscope API Key 出现 7 次，deepseek API Key 出现 2 次）

### 3.2 重复内容详情

#### Dashscope 配置（重复 7 次）

```yaml
api_key: "sk-878...661d"
api_base: "https://dashscope.aliyuncs.com/compatible-mode/v1"
```

**出现位置**：
- `model_map.default`
- `model_map.glm-5.1`
- `model_map.qwen3.6-plus`
- `model_map.qwen3.7-max`
- `title_model`
- `embedding_model`
- `summarizer_model`

#### DeepSeek 配置（重复 2 次）

```yaml
api_key: "sk-f8c...4414"
api_base: "https://api.deepseek.com/v1"
```

**出现位置**：
- `model_map.deepseek-v4-flash`
- `model_map.deepseek-v4-pro`

### 3.3 维护风险

| 风险场景 | 后果 |
|----------|------|
| API Key 轮换 | 需要修改 7+ 处，容易遗漏 |
| API Base 变更 | 需要修改 7+ 处，容易遗漏 |
| 新增模型 | 需要复制粘贴大量配置 |
| 配置不一致 | 部分模型使用旧配置，导致调用失败 |

---

## 4. 缺少调优参数

### 4.1 参数说明

| 参数 | 作用 | 默认行为 |
|------|------|----------|
| `temperature` | 控制输出随机性（0-2） | 模型默认值（通常 0.7-1.0） |
| `max_tokens` | 限制单次输出长度 | 模型最大输出长度 |
| `top_p` | 核采样参数（0-1） | 模型默认值（通常 1.0） |
| `timeout` | 请求超时时间 | 系统默认值 |
| `context_length` | 上下文窗口大小 | 自动检测 |

### 4.2 对比分析

#### Hermes Agent 的做法

```yaml
# Hermes 注释说明：
# context_length: Leave unset — Hermes auto-detects the correct value
# max_tokens: Leave unset to use the model's native output ceiling (recommended)

# 但支持按需配置：
model:
  default: "anthropic/claude-opus-4.6"
  # context_length: 131072  # 可选：手动指定
  # max_tokens: 8192        # 可选：限制输出长度
```

#### OpenCode 的做法

```jsonc
{
  "provider": {
    "xiaomi": {
      "models": {
        "mimo-v2.5-pro": {
          "name": "MiMo v2.5 Pro"
          // 使用默认参数
        }
      }
    }
  }
}
```

#### 当前配置

```yaml
# ❌ 完全没有调优参数
model_map:
  default:
    api_key: "sk-878...661d"
    api_base: "https://dashscope.aliyuncs.com/compatible-mode/v1"
    model_name: "kimi-k2.6"
    title: "Kimi K2.6"
    image_support: true
    # 缺少：temperature, max_tokens, timeout 等
```

### 4.3 影响分析

| 场景 | 无参数配置的影响 | 建议参数 |
|------|------------------|----------|
| **标题生成** | 输出可能过长或风格不一致 | `temperature: 0.3, max_tokens: 100` |
| **Embedding** | 无影响 | 使用模型默认值 |
| **摘要生成** | 输出长度不可控 | `temperature: 0.5, max_tokens: 500` |
| **对话响应** | 响应长度不可控 | `temperature: 0.7, max_tokens: 4096` |

### 4.4 参数配置建议

```yaml
# 标题生成模型 - 低随机性，短输出
title_model:
  model_name: "qwen3.5-flash"
  temperature: 0.3
  max_tokens: 100

# 摘要生成模型 - 中等随机性，中等输出
summarizer_model:
  model_name: "qwen3.5-flash"
  temperature: 0.5
  max_tokens: 500

# 对话响应模型 - 根据场景调整
model_map:
  default:
    model_name: "kimi-k2.6"
    temperature: 0.7
    max_tokens: 4096
```

---

## 5. 改进方案

### 5.1 方案一：引入 Provider 抽象（推荐）

```yaml
# Provider 定义
providers:
  dashscope:
    api_key: "${DASHSCOPE_API_KEY}"
    api_base: "https://dashscope.aliyuncs.com/compatible-mode/v1"
  deepseek:
    api_key: "${DEEPSEEK_API_KEY}"
    api_base: "https://api.deepseek.com/v1"

# 模型配置 - 引用 Provider
model_map:
  default:
    provider: dashscope
    model_name: "kimi-k2.6"
    title: "Kimi K2.6"
    description: "Kimi 最新最智能的模型"
    image_support: true
    temperature: 0.7
    max_tokens: 4096

  glm-5.1:
    provider: dashscope
    model_name: "glm-5.1"
    title: "GLM 5.1"
    description: "智谱AI推出的面向长程任务设计的模型"
    image_support: true
    temperature: 0.7
    max_tokens: 4096

  qwen3.6-plus:
    provider: dashscope
    model_name: "qwen3.6-plus"
    title: "Qwen3.6 Plus"
    description: "支持文本和图片输入"
    image_support: true
    temperature: 0.7
    max_tokens: 4096

  qwen3.7-max:
    provider: dashscope
    model_name: "qwen3.7-max"
    title: "Qwen3.7 Max"
    description: "Qwen3.7系列中规模最大、综合能力最强的Max模型"
    image_support: true
    temperature: 0.7
    max_tokens: 4096

  deepseek-v4-flash:
    provider: deepseek
    model_name: "deepseek-v4-flash"
    title: "DeepSeek V4 Flash"
    description: "轻量级混合专家模型，极速响应和高性价比"
    image_support: false
    temperature: 0.7
    max_tokens: 4096

  deepseek-v4-pro:
    provider: deepseek
    model_name: "deepseek-v4-pro"
    title: "DeepSeek V4 Pro"
    description: "旗舰级混合专家模型，世界顶级的推理性能"
    image_support: false
    temperature: 0.7
    max_tokens: 4096

# 辅助模型 - 引用 Provider
title_model:
  provider: dashscope
  model_name: "qwen3.5-flash"
  temperature: 0.3
  max_tokens: 100

embedding_model:
  provider: dashscope
  model_name: "text-embedding-v4"
  embedding_dimension: 1024

summarizer_model:
  provider: dashscope
  model_name: "qwen3.5-flash"
  temperature: 0.5
  max_tokens: 500
```

### 5.2 方案二：YAML 锚点（轻量级）

```yaml
# 定义公共配置锚点
dashscope_common: &dashscope
  api_key: "${DASHSCOPE_API_KEY}"
  api_base: "https://dashscope.aliyuncs.com/compatible-mode/v1"

deepseek_common: &deepseek
  api_key: "${DEEPSEEK_API_KEY}"
  api_base: "https://api.deepseek.com/v1"

# 模型配置 - 使用锚点
model_map:
  default:
    <<: *dashscope
    model_name: "kimi-k2.6"
    title: "Kimi K2.6"
    image_support: true
    temperature: 0.7
    max_tokens: 4096

  deepseek-v4-pro:
    <<: *deepseek
    model_name: "deepseek-v4-pro"
    title: "DeepSeek V4 Pro"
    temperature: 0.7
    max_tokens: 4096

# 辅助模型
title_model:
  <<: *dashscope
  model_name: "qwen3.5-flash"
  temperature: 0.3
  max_tokens: 100
```

### 5.3 方案对比

| 维度 | 方案一（Provider 抽象） | 方案二（YAML 锚点） |
|------|------------------------|---------------------|
| 架构清晰度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| 扩展性 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| 实现复杂度 | 中等 | 低 |
| 向后兼容 | 需要适配 | 兼容 |
| 推荐场景 | 长期维护、多 Provider | 快速修复、单 Provider |

---

## 6. 迁移步骤

### 6.1 采用方案一的迁移步骤

#### 步骤 1：修改配置解析逻辑

```python
# app/schemas/config.py 或 app/core/config.py

class ProviderConfig(BaseModel):
    """Provider 配置"""
    api_key: str
    api_base: str

class LLMConfig(BaseModel):
    """模型配置"""
    provider: str  # 引用 provider 名称
    model_name: str
    title: str = ""
    description: str = ""
    image_support: bool = False
    temperature: float = 0.7
    max_tokens: int = 4096

class Settings(BaseSettings):
    providers: Dict[str, ProviderConfig] = {}
    model_map: Dict[str, LLMConfig] = {}
    # ...
```

#### 步骤 2：修改配置加载逻辑

```python
# 在配置加载时解析 provider 引用

def resolve_model_config(model_config: LLMConfig, providers: Dict[str, ProviderConfig]) -> dict:
    """解析模型配置，填充 provider 信息"""
    provider = providers.get(model_config.provider)
    if not provider:
        raise ValueError(f"Provider '{model_config.provider}' not found")

    return {
        "api_key": provider.api_key,
        "api_base": provider.api_base,
        "model_name": model_config.model_name,
        "temperature": model_config.temperature,
        "max_tokens": model_config.max_tokens,
        # ...
    }
```

#### 步骤 3：更新 Nacos 配置

按照方案一的格式更新 Nacos 配置文件。

#### 步骤 4：添加环境变量

```bash
# backend/.env
DASHSCOPE_API_KEY=sk-878...661d
DEEPSEEK_API_KEY=sk-f8c...4414
```

#### 步骤 5：测试验证

```bash
# 启动服务测试
make dev

# 验证配置加载
curl http://localhost:8000/health
```

### 6.2 采用方案二的迁移步骤

#### 步骤 1：直接更新 Nacos 配置

使用 YAML 锚点格式更新配置文件。

#### 步骤 2：添加环境变量

同方案一。

#### 步骤 3：测试验证

同方案一。

---

## 附录：相关配置示例

### A. Hermes Agent 完整配置示例

```yaml
model:
  default: mimo-v2.5-pro
  provider: xiaomi
  base_url: https://token-plan-cn.xiaomimimo.com/v1

providers: {}

auxiliary:
  vision:
    provider: auto
    model: ""
  compression:
    provider: auto
    model: ""
```

### B. OpenCode 完整配置示例

```jsonc
{
  "provider": {
    "xiaomi": {
      "name": "Xiaomi MiMo",
      "api": "openai",
      "options": {
        "apiKey": "***",
        "baseURL": "https://token-plan-cn.xiaomimimo.com/v1"
      },
      "models": {
        "mimo-v2.5-pro": { "name": "MiMo v2.5 Pro" }
      }
    }
  },
  "model": "xiaomi/mimo-v2.5-pro"
}
```

---

## 参考资料

- [Hermes Agent 配置文档](https://hermes-agent.nousresearch.com/docs)
- [OpenCode 配置文档](https://opencode.ai/docs)
- [OpenAI API 参数说明](https://platform.openai.com/docs/api-reference/chat/create)
- [DashScope API 参数说明](https://help.aliyun.com/zh/dashscope/developer-reference/api-details)
