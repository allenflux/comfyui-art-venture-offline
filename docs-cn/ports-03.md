# Art Venture · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `AV_OpenRouterApi`　·　菜单 `ArtVenture/LLM`

![OpenRouter API · 接线图](art/node-021.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `openrouter_api_key` | `STRING` | 文本 |
| 必填 | `endpoint` | `STRING` | 文本 |
| 输出 1 | `LLM_API` | `LLM_API` | — |

<a name="node-22"></a>

### \[Deprecated\] ControlNet Preprocessor

工作流标识 `AV_ControlNetPreprocessor`　·　菜单 `ArtVenture/Loaders`

![(Deprecated) ControlNet Preprocessor · 接线图](art/node-022.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `preprocessor` | `COMBO` | 下拉选项 |
| 必填 | `sd_version` | `COMBO` | 下拉选项 |
| 可选 | `resolution` | `INT` | 64 ～ 2048 |
| 可选 | `preprocessor_override` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `CNET_NAME` | `STRING` | 文本 |

<a name="node-23"></a>

### ControlNet Loader

工作流标识 `AV_ControlNetEfficientLoader`　·　菜单 `ArtVenture/Loaders`

![ControlNet Loader · 接线图](art/node-023.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `preprocessor` | `COMBO` | 下拉选项 |
| 可选 | `control_net_override` | `STRING` | 文本 |
| 可选 | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `resolution` | `INT` | 64 ～ 2048 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-24"></a>

### ControlNet Loader

工作流标识 `AV_ControlNetLoader`　·　菜单 `ArtVenture/Loaders`

![ControlNet Loader · 接线图](art/node-024.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 可选 | `control_net_override` | `STRING` | 文本 |
| 可选 | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-25"></a>

### ControlNet Loader Adv.

工作流标识 `AV_ControlNetEfficientLoaderAdvanced`　·　菜单 `ArtVenture/Loaders`

![ControlNet Loader Adv. · 接线图](art/node-025.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `preprocessor` | `COMBO` | 下拉选项 |
| 可选 | `control_net_override` | `STRING` | 文本 |
| 可选 | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `resolution` | `INT` | 64 ～ 2048 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |

<a name="node-26"></a>

### ControlNet Stacker

工作流标识 `AV_ControlNetEfficientStackerSimple`　·　菜单 `ArtVenture/Loaders`

![ControlNet Stacker · 接线图](art/node-026.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `preprocessor` | `COMBO` | 下拉选项 |
| 可选 | `cnet_stack` | `CONTROL_NET_STACK` | — |
| 可选 | `control_net_override` | `STRING` | 文本 |
| 可选 | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `resolution` | `INT` | 64 ～ 2048 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 输出 1 | `CNET_STACK` | `CONTROL_NET_STACK` | — |

<a name="node-27"></a>

### ControlNet Stacker Adv.

工作流标识 `AV_ControlNetEfficientStacker`　·　菜单 `ArtVenture/Loaders`

![ControlNet Stacker Adv. · 接线图](art/node-027.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `preprocessor` | `COMBO` | 下拉选项 |
| 可选 | `cnet_stack` | `CONTROL_NET_STACK` | — |
| 可选 | `control_net_override` | `STRING` | 文本 |
| 可选 | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `resolution` | `INT` | 64 ～ 2048 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 输出 1 | `CNET_STACK` | `CONTROL_NET_STACK` | — |

<a name="node-28"></a>

### Lora List Loader

工作流标识 `AV_LoraListLoader`　·　菜单 `ArtVenture/Loaders`

![Lora List Loader · 接线图](art/node-028.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `data` | `STRING` | 文本 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |

<a name="node-29"></a>

### Lora List Stacker

工作流标识 `AV_LoraListStacker`　·　菜单 `ArtVenture/Loaders`

![Lora List Stacker · 接线图](art/node-029.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `data` | `STRING` | 文本 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `LORA_STACK` | `LORA_STACK` | — |

<a name="node-30"></a>

### Lora Loader

工作流标识 `AV_LoraLoader`　·　菜单 `ArtVenture/Loaders`

![Lora Loader · 接线图](art/node-030.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -100.0 ～ 100.0 |
| 必填 | `strength_clip` | `FLOAT` | -100.0 ～ 100.0 |
| 可选 | `lora_override` | `STRING` | 文本 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
