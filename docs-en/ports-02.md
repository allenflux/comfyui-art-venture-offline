# Art Venture · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `AV_AwsBedrockClaudeApi` · Menu `ArtVenture/LLM`

![AWS Bedrock Claude API · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `aws_access_key_id` | `STRING` | Text |
| Required | `aws_secret_access_key` | `STRING` | Text |
| Required | `aws_session_token` | `STRING` | Text |
| Required | `region` | `COMBO` | Dropdown |
| Required | `version` | `COMBO` | Dropdown |
| Output 1 | `llm_api` | `LLM_API` | — |

<a name="node-12"></a>

### AWS Bedrock Mistral API

Workflow ID `AV_AwsBedrockMistralApi` · Menu `ArtVenture/LLM`

![AWS Bedrock Mistral API · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `aws_access_key_id` | `STRING` | Text |
| Required | `aws_secret_access_key` | `STRING` | Text |
| Required | `aws_session_token` | `STRING` | Text |
| Required | `region` | `COMBO` | Dropdown |
| Output 1 | `llm_api` | `LLM_API` | — |

<a name="node-13"></a>

### Claude API

Workflow ID `AV_ClaudeApi` · Menu `ArtVenture/LLM`

![Claude API · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `claude_api_key` | `STRING` | Text |
| Required | `endpoint` | `STRING` | Text |
| Required | `version` | `COMBO` | Dropdown |
| Output 1 | `llm_api` | `LLM_API` | — |

<a name="node-14"></a>

### Gemini API

Workflow ID `AV_GeminiApi` · Menu `ArtVenture/LLM`

![Gemini API · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `gemini_api_key` | `STRING` | Text |
| Required | `endpoint` | `STRING` | Text |
| Output 1 | `llm_api` | `LLM_API` | — |

<a name="node-15"></a>

### LLM API Config

Workflow ID `AV_LLMApiConfig` · Menu `ArtVenture/LLM`

![LLM API Config · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `COMBO` | Dropdown |
| Required | `max_token` | `INT` | 1 to 102400 |
| Required | `temperature` | `FLOAT` | 0 to 1.0 |
| Optional | `custom_model` | `STRING` | Text |
| Output 1 | `llm_config` | `LLM_CONFIG` | — |

<a name="node-16"></a>

### LLM Chat

Workflow ID `AV_LLMChat` · Menu `ArtVenture/LLM`

![LLM Chat · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `messages` | `LLM_MESSAGE` | — |
| Required | `api` | `LLM_API` | — |
| Required | `config` | `LLM_CONFIG` | — |
| Required | `seed` | `INT` | Integer |
| Output 1 | `text` | `STRING` | Text |
| Output 2 | `(optional) images` | `IMAGE` | Image batch |

<a name="node-17"></a>

### LLM Completion

Workflow ID `AV_LLMCompletion` · Menu `ArtVenture/LLM`

![LLM Completion · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompt` | `STRING` | Text |
| Required | `api` | `LLM_API` | — |
| Required | `config` | `LLM_CONFIG` | — |
| Required | `seed` | `INT` | Integer |
| Output 1 | `text` | `STRING` | Text |
| Output 2 | `(optional) images` | `IMAGE` | Image batch |

<a name="node-18"></a>

### LLM Message

Workflow ID `AV_LLMMessage` · Menu `ArtVenture/LLM`

![LLM Message · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `role` | `COMBO` | Dropdown |
| Required | `text` | `STRING` | Text |
| Optional | `messages` | `LLM_MESSAGE` | — |
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `image_2` | `IMAGE` | Image batch |
| Optional | `image_3` | `IMAGE` | Image batch |
| Optional | `image_4` | `IMAGE` | Image batch |
| Output 1 | `messages` | `LLM_MESSAGE` | — |

<a name="node-19"></a>

### NanoBanana API Config

Workflow ID `AV_NanoBananaApiConfig` · Menu `ArtVenture/LLM`

![NanoBanana API Config · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `COMBO` | Dropdown |
| Required | `temperature` | `FLOAT` | 0 to 1.0 |
| Required | `modalities` | `COMBO` | Dropdown |
| Required | `aspect_ratio` | `COMBO` | Dropdown |
| Required | `resolution` | `COMBO` | Dropdown |
| Output 1 | `llm_config` | `LLM_CONFIG` | — |

<a name="node-20"></a>

### OpenAI API

Workflow ID `AV_OpenAIApi` · Menu `ArtVenture/LLM`

![OpenAI API · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `openai_api_key` | `STRING` | Text |
| Required | `endpoint` | `STRING` | Text |
| Output 1 | `LLM_API` | `LLM_API` | — |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
