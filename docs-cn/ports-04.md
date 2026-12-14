# Art Venture · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [VAE Loader](#node-31) | `AV_VAELoader` | 1 / 1 | `VAE` |
| [\[Deprecated\] Checkpoint Merge](#node-32) | `AV_CheckpointMerge` | 3 / 0 | `MODEL` |
| [Checkpoint Save](#node-33) | `AV_CheckpointSave` | 4 / 1 | 执行终点 |
| [Checkpoint Models to Pipe](#node-34) | `AV_CheckpointModelsToParametersPipe` | 1 / 8 | `PIPE` |
| [Pipe to Checkpoint Models](#node-35) | `AV_ParametersPipeToCheckpointModels` | 1 / 0 | `PIPE` · `CHECKPOINT_NAME` · `VAE_NAME` … |
| [Pipe to Prompts](#node-36) | `AV_ParametersPipeToPrompts` | 1 / 0 | `PIPE` · `STRING` · `IMAGE` … |
| [Prompts to Pipe](#node-37) | `AV_PromptsToParametersPipe` | 2 / 3 | `PIPE` |
| [Color Blend](#node-38) | `ColorBlend` | 2 / 0 | `IMAGE` |
| [Color Correct](#node-39) | `ColorCorrect` | 7 / 0 | `IMAGE` |
| [KSampler Adv. Fooocus](#node-40) | `Fooocus_KSamplerAdvanced` | 13 / 1 | `LATENT` |

<a name="node-31"></a>

### VAE Loader

工作流标识 `AV_VAELoader`　·　菜单 `ArtVenture/Loaders`

![VAE Loader · 接线图](art/node-031.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vae_name` | `COMBO` | 下拉选项 |
| 可选 | `vae_override` | `STRING` | 文本 |
| 输出 1 | `VAE` | `VAE` | 图像编解码器 |

<a name="node-32"></a>

### \[Deprecated\] Checkpoint Merge

工作流标识 `AV_CheckpointMerge`　·　菜单 `ArtVenture/Model Merging`

![(Deprecated) Checkpoint Merge · 接线图](art/node-032.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model1` | `MODEL` | 扩散模型 |
| 必填 | `model2` | `MODEL` | 扩散模型 |
| 必填 | `model1_weight` | `FLOAT` | -1.0 ～ 1.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-33"></a>

### Checkpoint Save

工作流标识 `AV_CheckpointSave`　·　菜单 `ArtVenture/Model Merging`

![Checkpoint Save · 接线图](art/node-033.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `filename_prefix` | `STRING` | 文本 |
| 可选 | `dtype` | `COMBO` | `float16` / `float32` |

可作为工作流执行终点。

<a name="node-34"></a>

### Checkpoint Models to Pipe

工作流标识 `AV_CheckpointModelsToParametersPipe`　·　菜单 `ArtVenture/Parameters`

![Checkpoint Models to Pipe · 接线图](art/node-034.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ckpt_name` | `COMBO` | 下拉选项 |
| 可选 | `pipe` | `PIPE` | — |
| 可选 | `secondary_ckpt_name` | `COMBO` | 下拉选项 |
| 可选 | `vae_name` | `COMBO` | 下拉选项 |
| 可选 | `upscaler_name` | `COMBO` | 下拉选项 |
| 可选 | `secondary_upscaler_name` | `COMBO` | 下拉选项 |
| 可选 | `lora_1_name` | `COMBO` | 下拉选项 |
| 可选 | `lora_2_name` | `COMBO` | 下拉选项 |
| 可选 | `lora_3_name` | `COMBO` | 下拉选项 |
| 输出 1 | `PIPE` | `PIPE` | — |

<a name="node-35"></a>

### Pipe to Checkpoint Models

工作流标识 `AV_ParametersPipeToCheckpointModels`　·　菜单 `ArtVenture/Parameters`

![Pipe to Checkpoint Models · 接线图](art/node-035.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pipe` | `PIPE` | — |
| 输出 1 | `pipe` | `PIPE` | — |
| 输出 2 | `ckpt_name` | `CHECKPOINT_NAME` | — |
| 输出 3 | `secondary_ckpt_name` | `CHECKPOINT_NAME` | — |
| 输出 4 | `vae_name` | `VAE_NAME` | — |
| 输出 5 | `upscaler_name` | `UPSCALER_NAME` | — |
| 输出 6 | `secondary_upscaler_name` | `UPSCALER_NAME` | — |
| 输出 7 | `lora_1_name` | `LORA_NAME` | — |
| 输出 8 | `lora_2_name` | `LORA_NAME` | — |
| 输出 9 | `lora_3_name` | `LORA_NAME` | — |

<a name="node-36"></a>

### Pipe to Prompts

工作流标识 `AV_ParametersPipeToPrompts`　·　菜单 `ArtVenture/Parameters`

![Pipe to Prompts · 接线图](art/node-036.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pipe` | `PIPE` | — |
| 输出 1 | `pipe` | `PIPE` | — |
| 输出 2 | `positive` | `STRING` | 文本 |
| 输出 3 | `negative` | `STRING` | 文本 |
| 输出 4 | `image` | `IMAGE` | 图像批次 |
| 输出 5 | `mask` | `MASK` | 遮罩 |

<a name="node-37"></a>

### Prompts to Pipe

工作流标识 `AV_PromptsToParametersPipe`　·　菜单 `ArtVenture/Parameters`

![Prompts to Pipe · 接线图](art/node-037.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `STRING` | 文本 |
| 必填 | `negative` | `STRING` | 文本 |
| 可选 | `pipe` | `PIPE` | — |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `PIPE` | `PIPE` | — |

<a name="node-38"></a>

### Color Blend

工作流标识 `ColorBlend`　·　菜单 `ArtVenture/Post Processing`

![Color Blend · 接线图](art/node-038.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `bw_layer` | `IMAGE` | 图像批次 |
| 必填 | `color_layer` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-39"></a>

### Color Correct

工作流标识 `ColorCorrect`　·　菜单 `ArtVenture/Post Processing`

![Color Correct · 接线图](art/node-039.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `temperature` | `FLOAT` | -100 ～ 100 |
| 必填 | `hue` | `FLOAT` | -90 ～ 90 |
| 必填 | `brightness` | `FLOAT` | -100 ～ 100 |
| 必填 | `contrast` | `FLOAT` | -100 ～ 100 |
| 必填 | `saturation` | `FLOAT` | -100 ～ 100 |
| 必填 | `gamma` | `FLOAT` | 0.2 ～ 2.2 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-40"></a>

### KSampler Adv. Fooocus

工作流标识 `Fooocus_KSamplerAdvanced`　·　菜单 `ArtVenture/Sampling`

![KSampler Adv. Fooocus · 接线图](art/node-040.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `add_noise` | `COMBO` | 下拉选项 |
| 必填 | `noise_seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `start_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `end_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `return_with_leftover_noise` | `COMBO` | 下拉选项 |
| 可选 | `sharpness` | `FLOAT` | 0.0 ～ 100.0 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)
