# Art Venture · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [OpenRouter API](#node-21) | `AV_OpenRouterApi` | 2 / 0 | `LLM_API` |
| [\[Deprecated\] ControlNet Preprocessor](#node-22) | `AV_ControlNetPreprocessor` | 3 / 2 | `IMAGE` · `STRING` |
| [ControlNet Loader](#node-23) | `AV_ControlNetEfficientLoader` | 5 / 4 | `CONDITIONING` |
| [ControlNet Loader](#node-24) | `AV_ControlNetLoader` | 1 / 2 | `CONTROL_NET` |
| [ControlNet Loader Adv.](#node-25) | `AV_ControlNetEfficientLoaderAdvanced` | 8 / 4 | `CONDITIONING` |
| [ControlNet Stacker](#node-26) | `AV_ControlNetEfficientStackerSimple` | 4 / 5 | `CONTROL_NET_STACK` |
| [ControlNet Stacker Adv.](#node-27) | `AV_ControlNetEfficientStacker` | 6 / 5 | `CONTROL_NET_STACK` |
| [Lora List Loader](#node-28) | `AV_LoraListLoader` | 3 / 0 | `MODEL` · `CLIP` |
| [Lora List Stacker](#node-29) | `AV_LoraListStacker` | 1 / 1 | `LORA_STACK` |
| [Lora Loader](#node-30) | `AV_LoraLoader` | 5 / 2 | `MODEL` · `CLIP` |

<a name="node-21"></a>

### OpenRouter API

Workflow ID `AV_OpenRouterApi` · Menu `ArtVenture/LLM`

![OpenRouter API · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `openrouter_api_key` | `STRING` | Text |
| Required | `endpoint` | `STRING` | Text |
| Output 1 | `LLM_API` | `LLM_API` | — |

<a name="node-22"></a>

### \[Deprecated\] ControlNet Preprocessor

Workflow ID `AV_ControlNetPreprocessor` · Menu `ArtVenture/Loaders`

![(Deprecated) ControlNet Preprocessor · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `preprocessor` | `COMBO` | Dropdown |
| Required | `sd_version` | `COMBO` | Dropdown |
| Optional | `resolution` | `INT` | 64 to 2048 |
| Optional | `preprocessor_override` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `CNET_NAME` | `STRING` | Text |

<a name="node-23"></a>

### ControlNet Loader

Workflow ID `AV_ControlNetEfficientLoader` · Menu `ArtVenture/Loaders`

![ControlNet Loader · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `control_net_name` | `COMBO` | Dropdown |
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `image` | `IMAGE` | Image batch |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `preprocessor` | `COMBO` | Dropdown |
| Optional | `control_net_override` | `STRING` | Text |
| Optional | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| Optional | `resolution` | `INT` | 64 to 2048 |
| Optional | `enabled` | `BOOLEAN` | Boolean |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-24"></a>

### ControlNet Loader

Workflow ID `AV_ControlNetLoader` · Menu `ArtVenture/Loaders`

![ControlNet Loader · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `control_net_name` | `COMBO` | Dropdown |
| Optional | `control_net_override` | `STRING` | Text |
| Optional | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

<a name="node-25"></a>

### ControlNet Loader Adv.

Workflow ID `AV_ControlNetEfficientLoaderAdvanced` · Menu `ArtVenture/Loaders`

![ControlNet Loader Adv. · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `control_net_name` | `COMBO` | Dropdown |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `image` | `IMAGE` | Image batch |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `preprocessor` | `COMBO` | Dropdown |
| Optional | `control_net_override` | `STRING` | Text |
| Optional | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| Optional | `resolution` | `INT` | 64 to 2048 |
| Optional | `enabled` | `BOOLEAN` | Boolean |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |

<a name="node-26"></a>

### ControlNet Stacker

Workflow ID `AV_ControlNetEfficientStackerSimple` · Menu `ArtVenture/Loaders`

![ControlNet Stacker · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `control_net_name` | `COMBO` | Dropdown |
| Required | `image` | `IMAGE` | Image batch |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `preprocessor` | `COMBO` | Dropdown |
| Optional | `cnet_stack` | `CONTROL_NET_STACK` | — |
| Optional | `control_net_override` | `STRING` | Text |
| Optional | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| Optional | `resolution` | `INT` | 64 to 2048 |
| Optional | `enabled` | `BOOLEAN` | Boolean |
| Output 1 | `CNET_STACK` | `CONTROL_NET_STACK` | — |

<a name="node-27"></a>

### ControlNet Stacker Adv.

Workflow ID `AV_ControlNetEfficientStacker` · Menu `ArtVenture/Loaders`

![ControlNet Stacker Adv. · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `control_net_name` | `COMBO` | Dropdown |
| Required | `image` | `IMAGE` | Image batch |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `preprocessor` | `COMBO` | Dropdown |
| Optional | `cnet_stack` | `CONTROL_NET_STACK` | — |
| Optional | `control_net_override` | `STRING` | Text |
| Optional | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| Optional | `resolution` | `INT` | 64 to 2048 |
| Optional | `enabled` | `BOOLEAN` | Boolean |
| Output 1 | `CNET_STACK` | `CONTROL_NET_STACK` | — |

<a name="node-28"></a>

### Lora List Loader

Workflow ID `AV_LoraListLoader` · Menu `ArtVenture/Loaders`

![Lora List Loader · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `data` | `STRING` | Text |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |

<a name="node-29"></a>

### Lora List Stacker

Workflow ID `AV_LoraListStacker` · Menu `ArtVenture/Loaders`

![Lora List Stacker · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `data` | `STRING` | Text |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Output 1 | `LORA_STACK` | `LORA_STACK` | — |

<a name="node-30"></a>

### Lora Loader

Workflow ID `AV_LoraLoader` · Menu `ArtVenture/Loaders`

![Lora Loader · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `strength_model` | `FLOAT` | -100.0 to 100.0 |
| Required | `strength_clip` | `FLOAT` | -100.0 to 100.0 |
| Optional | `lora_override` | `STRING` | Text |
| Optional | `enabled` | `BOOLEAN` | Boolean |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
