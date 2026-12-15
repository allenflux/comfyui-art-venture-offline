# Art Venture · Node reference

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [VAE Loader](#node-31) | `AV_VAELoader` | 1 / 1 | `VAE` |
| [\[Deprecated\] Checkpoint Merge](#node-32) | `AV_CheckpointMerge` | 3 / 0 | `MODEL` |
| [Checkpoint Save](#node-33) | `AV_CheckpointSave` | 4 / 1 | Output node |
| [Checkpoint Models to Pipe](#node-34) | `AV_CheckpointModelsToParametersPipe` | 1 / 8 | `PIPE` |
| [Pipe to Checkpoint Models](#node-35) | `AV_ParametersPipeToCheckpointModels` | 1 / 0 | `PIPE` · `CHECKPOINT_NAME` · `VAE_NAME` … |
| [Pipe to Prompts](#node-36) | `AV_ParametersPipeToPrompts` | 1 / 0 | `PIPE` · `STRING` · `IMAGE` … |
| [Prompts to Pipe](#node-37) | `AV_PromptsToParametersPipe` | 2 / 3 | `PIPE` |
| [Color Blend](#node-38) | `ColorBlend` | 2 / 0 | `IMAGE` |
| [Color Correct](#node-39) | `ColorCorrect` | 7 / 0 | `IMAGE` |
| [KSampler Adv. Fooocus](#node-40) | `Fooocus_KSamplerAdvanced` | 13 / 1 | `LATENT` |

<a name="node-31"></a>

### VAE Loader

Workflow ID `AV_VAELoader` · Menu `ArtVenture/Loaders`

![VAE Loader · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vae_name` | `COMBO` | Dropdown |
| Optional | `vae_override` | `STRING` | Text |
| Output 1 | `VAE` | `VAE` | VAE |

<a name="node-32"></a>

### \[Deprecated\] Checkpoint Merge

Workflow ID `AV_CheckpointMerge` · Menu `ArtVenture/Model Merging`

![(Deprecated) Checkpoint Merge · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model1` | `MODEL` | Diffusion model |
| Required | `model2` | `MODEL` | Diffusion model |
| Required | `model1_weight` | `FLOAT` | -1.0 to 1.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-33"></a>

### Checkpoint Save

Workflow ID `AV_CheckpointSave` · Menu `ArtVenture/Model Merging`

![Checkpoint Save · wiring diagram](../docs-cn/art/node-033.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `filename_prefix` | `STRING` | Text |
| Optional | `dtype` | `COMBO` | `float16` / `float32` |

This node can serve as a workflow output.

<a name="node-34"></a>

### Checkpoint Models to Pipe

Workflow ID `AV_CheckpointModelsToParametersPipe` · Menu `ArtVenture/Parameters`

![Checkpoint Models to Pipe · wiring diagram](../docs-cn/art/node-034.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ckpt_name` | `COMBO` | Dropdown |
| Optional | `pipe` | `PIPE` | — |
| Optional | `secondary_ckpt_name` | `COMBO` | Dropdown |
| Optional | `vae_name` | `COMBO` | Dropdown |
| Optional | `upscaler_name` | `COMBO` | Dropdown |
| Optional | `secondary_upscaler_name` | `COMBO` | Dropdown |
| Optional | `lora_1_name` | `COMBO` | Dropdown |
| Optional | `lora_2_name` | `COMBO` | Dropdown |
| Optional | `lora_3_name` | `COMBO` | Dropdown |
| Output 1 | `PIPE` | `PIPE` | — |

<a name="node-35"></a>

### Pipe to Checkpoint Models

Workflow ID `AV_ParametersPipeToCheckpointModels` · Menu `ArtVenture/Parameters`

![Pipe to Checkpoint Models · wiring diagram](../docs-cn/art/node-035.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pipe` | `PIPE` | — |
| Output 1 | `pipe` | `PIPE` | — |
| Output 2 | `ckpt_name` | `CHECKPOINT_NAME` | — |
| Output 3 | `secondary_ckpt_name` | `CHECKPOINT_NAME` | — |
| Output 4 | `vae_name` | `VAE_NAME` | — |
| Output 5 | `upscaler_name` | `UPSCALER_NAME` | — |
| Output 6 | `secondary_upscaler_name` | `UPSCALER_NAME` | — |
| Output 7 | `lora_1_name` | `LORA_NAME` | — |
| Output 8 | `lora_2_name` | `LORA_NAME` | — |
| Output 9 | `lora_3_name` | `LORA_NAME` | — |

<a name="node-36"></a>

### Pipe to Prompts

Workflow ID `AV_ParametersPipeToPrompts` · Menu `ArtVenture/Parameters`

![Pipe to Prompts · wiring diagram](../docs-cn/art/node-036.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pipe` | `PIPE` | — |
| Output 1 | `pipe` | `PIPE` | — |
| Output 2 | `positive` | `STRING` | Text |
| Output 3 | `negative` | `STRING` | Text |
| Output 4 | `image` | `IMAGE` | Image batch |
| Output 5 | `mask` | `MASK` | Mask |

<a name="node-37"></a>

### Prompts to Pipe

Workflow ID `AV_PromptsToParametersPipe` · Menu `ArtVenture/Parameters`

![Prompts to Pipe · wiring diagram](../docs-cn/art/node-037.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `STRING` | Text |
| Required | `negative` | `STRING` | Text |
| Optional | `pipe` | `PIPE` | — |
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `mask` | `MASK` | Mask |
| Output 1 | `PIPE` | `PIPE` | — |

<a name="node-38"></a>

### Color Blend

Workflow ID `ColorBlend` · Menu `ArtVenture/Post Processing`

![Color Blend · wiring diagram](../docs-cn/art/node-038.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `bw_layer` | `IMAGE` | Image batch |
| Required | `color_layer` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-39"></a>

### Color Correct

Workflow ID `ColorCorrect` · Menu `ArtVenture/Post Processing`

![Color Correct · wiring diagram](../docs-cn/art/node-039.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `temperature` | `FLOAT` | -100 to 100 |
| Required | `hue` | `FLOAT` | -90 to 90 |
| Required | `brightness` | `FLOAT` | -100 to 100 |
| Required | `contrast` | `FLOAT` | -100 to 100 |
| Required | `saturation` | `FLOAT` | -100 to 100 |
| Required | `gamma` | `FLOAT` | 0.2 to 2.2 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-40"></a>

### KSampler Adv. Fooocus

Workflow ID `Fooocus_KSamplerAdvanced` · Menu `ArtVenture/Sampling`

![KSampler Adv. Fooocus · wiring diagram](../docs-cn/art/node-040.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `add_noise` | `COMBO` | Dropdown |
| Required | `noise_seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `start_at_step` | `INT` | 0 to 10000 |
| Required | `end_at_step` | `INT` | 0 to 10000 |
| Required | `return_with_leftover_noise` | `COMBO` | Dropdown |
| Optional | `sharpness` | `FLOAT` | 0.0 to 100.0 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)
