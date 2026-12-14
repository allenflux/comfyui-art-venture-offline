# comfyui-art-venture · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [AWS Bedrock Claude API](#node-11) | `AV_AwsBedrockClaudeApi` | 5 / 0 | `LLM_API` |
| [AWS Bedrock Mistral API](#node-12) | `AV_AwsBedrockMistralApi` | 4 / 0 | `LLM_API` |
| [Claude API](#node-13) | `AV_ClaudeApi` | 3 / 0 | `LLM_API` |
| [Gemini API](#node-14) | `AV_GeminiApi` | 2 / 0 | `LLM_API` |
| [LLM API Config](#node-15) | `AV_LLMApiConfig` | 3 / 1 | `LLM_CONFIG` |
| [LLM Chat](#node-16) | `AV_LLMChat` | 4 / 0 | `STRING` · `IMAGE` |
| [LLM Completion](#node-17) | `AV_LLMCompletion` | 4 / 0 | `STRING` · `IMAGE` |
| [LLM Message](#node-18) | `AV_LLMMessage` | 2 / 5 | `LLM_MESSAGE` |
| [NanoBanana API Config](#node-19) | `AV_NanoBananaApiConfig` | 5 / 0 | `LLM_CONFIG` |
| [OpenAI API](#node-20) | `AV_OpenAIApi` | 2 / 0 | `LLM_API` |

<a name="node-11"></a>

### AWS Bedrock Claude API

工作流标识 `AV_AwsBedrockClaudeApi`　·　菜单 `ArtVenture/LLM`

```mermaid
flowchart LR
    N["AWS Bedrock Claude API"]
    A["aws_access_key_id · STRING<br/>aws_secret_access_key · STRING<br/>aws_session_token · STRING<br/>region · COMBO<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["llm_api · LLM_API"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `aws_access_key_id` | `STRING` | 文本 |
| 必填 | `aws_secret_access_key` | `STRING` | 文本 |
| 必填 | `aws_session_token` | `STRING` | 文本 |
| 必填 | `region` | `COMBO` | 下拉选项 |
| 必填 | `version` | `COMBO` | 下拉选项 |
| 输出 1 | `llm_api` | `LLM_API` | — |

<a name="node-12"></a>

### AWS Bedrock Mistral API

工作流标识 `AV_AwsBedrockMistralApi`　·　菜单 `ArtVenture/LLM`

```mermaid
flowchart LR
    N["AWS Bedrock Mistral API"]
    A["aws_access_key_id · STRING<br/>aws_secret_access_key · STRING<br/>aws_session_token · STRING<br/>region · COMBO"] -->|必填| N
    N -->|输出| Z["llm_api · LLM_API"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `aws_access_key_id` | `STRING` | 文本 |
| 必填 | `aws_secret_access_key` | `STRING` | 文本 |
| 必填 | `aws_session_token` | `STRING` | 文本 |
| 必填 | `region` | `COMBO` | 下拉选项 |
| 输出 1 | `llm_api` | `LLM_API` | — |

<a name="node-13"></a>

### Claude API

工作流标识 `AV_ClaudeApi`　·　菜单 `ArtVenture/LLM`

```mermaid
flowchart LR
    N["Claude API"]
    A["claude_api_key · STRING<br/>endpoint · STRING<br/>version · COMBO"] -->|必填| N
    N -->|输出| Z["llm_api · LLM_API"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `claude_api_key` | `STRING` | 文本 |
| 必填 | `endpoint` | `STRING` | 文本 |
| 必填 | `version` | `COMBO` | 下拉选项 |
| 输出 1 | `llm_api` | `LLM_API` | — |

<a name="node-14"></a>

### Gemini API

工作流标识 `AV_GeminiApi`　·　菜单 `ArtVenture/LLM`

```mermaid
flowchart LR
    N["Gemini API"]
    A["gemini_api_key · STRING<br/>endpoint · STRING"] -->|必填| N
    N -->|输出| Z["llm_api · LLM_API"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `gemini_api_key` | `STRING` | 文本 |
| 必填 | `endpoint` | `STRING` | 文本 |
| 输出 1 | `llm_api` | `LLM_API` | — |

<a name="node-15"></a>

### LLM API Config

工作流标识 `AV_LLMApiConfig`　·　菜单 `ArtVenture/LLM`

```mermaid
flowchart LR
    N["LLM API Config"]
    A["model · COMBO<br/>max_token · INT<br/>temperature · FLOAT"] -->|必填| N
    B["custom_model · STRING"] -->|可选| N
    N -->|输出| Z["llm_config · LLM_CONFIG"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `max_token` | `INT` | 1 ～ 102400 |
| 必填 | `temperature` | `FLOAT` | 0 ～ 1.0 |
| 可选 | `custom_model` | `STRING` | 文本 |
| 输出 1 | `llm_config` | `LLM_CONFIG` | — |

<a name="node-16"></a>

### LLM Chat

工作流标识 `AV_LLMChat`　·　菜单 `ArtVenture/LLM`

```mermaid
flowchart LR
    N["LLM Chat"]
    A["messages · LLM_MESSAGE<br/>api · LLM_API<br/>config · LLM_CONFIG<br/>seed · INT"] -->|必填| N
    N -->|输出| Z["text · STRING<br/>(optional) images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `messages` | `LLM_MESSAGE` | — |
| 必填 | `api` | `LLM_API` | — |
| 必填 | `config` | `LLM_CONFIG` | — |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `text` | `STRING` | 文本 |
| 输出 2 | `(optional) images` | `IMAGE` | 图像批次 |

<a name="node-17"></a>

### LLM Completion

工作流标识 `AV_LLMCompletion`　·　菜单 `ArtVenture/LLM`

```mermaid
flowchart LR
    N["LLM Completion"]
    A["prompt · STRING<br/>api · LLM_API<br/>config · LLM_CONFIG<br/>seed · INT"] -->|必填| N
    N -->|输出| Z["text · STRING<br/>(optional) images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `api` | `LLM_API` | — |
| 必填 | `config` | `LLM_CONFIG` | — |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `text` | `STRING` | 文本 |
| 输出 2 | `(optional) images` | `IMAGE` | 图像批次 |

<a name="node-18"></a>

### LLM Message

工作流标识 `AV_LLMMessage`　·　菜单 `ArtVenture/LLM`

```mermaid
flowchart LR
    N["LLM Message"]
    A["role · COMBO<br/>text · STRING"] -->|必填| N
    B["messages · LLM_MESSAGE<br/>image · IMAGE<br/>image_2 · IMAGE<br/>image_3 · IMAGE<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["messages · LLM_MESSAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `role` | `COMBO` | 下拉选项 |
| 必填 | `text` | `STRING` | 文本 |
| 可选 | `messages` | `LLM_MESSAGE` | — |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `image_2` | `IMAGE` | 图像批次 |
| 可选 | `image_3` | `IMAGE` | 图像批次 |
| 可选 | `image_4` | `IMAGE` | 图像批次 |
| 输出 1 | `messages` | `LLM_MESSAGE` | — |

<a name="node-19"></a>

### NanoBanana API Config

工作流标识 `AV_NanoBananaApiConfig`　·　菜单 `ArtVenture/LLM`

```mermaid
flowchart LR
    N["NanoBanana API Config"]
    A["model · COMBO<br/>temperature · FLOAT<br/>modalities · COMBO<br/>aspect_ratio · COMBO<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["llm_config · LLM_CONFIG"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `temperature` | `FLOAT` | 0 ～ 1.0 |
| 必填 | `modalities` | `COMBO` | 下拉选项 |
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 输出 1 | `llm_config` | `LLM_CONFIG` | — |

<a name="node-20"></a>

### OpenAI API

工作流标识 `AV_OpenAIApi`　·　菜单 `ArtVenture/LLM`

```mermaid
flowchart LR
    N["OpenAI API"]
    A["openai_api_key · STRING<br/>endpoint · STRING"] -->|必填| N
    N -->|输出| Z["LLM_API"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `openai_api_key` | `STRING` | 文本 |
| 必填 | `endpoint` | `STRING` | 文本 |
| 输出 1 | `LLM_API` | `LLM_API` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
