# Art Venture · Node reference

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [KSampler Fooocus](#node-41) | `Fooocus_KSampler` | 10 / 1 | `LATENT` |
| [Download and Load ISNet Model](#node-42) | `DownloadISNetModel` | 1 / 0 | `ISNET_MODEL` |
| [Get SAM Embedding](#node-43) | `GetSAMEmbedding` | 2 / 1 | `SAM_EMBEDDING` |
| [ISNet Loader](#node-44) | `ISNetLoader` | 1 / 0 | `ISNET_MODEL` |
| [ISNet Segment](#node-45) | `ISNetSegment` | 2 / 3 | `IMAGE` · `MASK` |
| [SAM Embedding to Image](#node-46) | `SAMEmbeddingToImage` | 1 / 0 | `IMAGE` |
| [SAM Loader](#node-47) | `AV_SAMLoader` | 1 / 0 | `AV_SAM_MODEL` |
| [Aspect Ratio](#node-48) | `AspectRatioSelector` | 1 / 0 | `STRING` · `INT` |
| [Boolean](#node-49) | `BooleanPrimitive` | 2 / 0 | `BOOLEAN` · `STRING` |
| [Checkpoint Name Selector](#node-50) | `CheckpointNameSelector` | 1 / 0 | `COMBO` · `STRING` |

<a name="node-41"></a>

### KSampler Fooocus

Workflow ID `Fooocus_KSampler` · Menu `ArtVenture/Sampling`

![KSampler Fooocus · wiring diagram](../docs-cn/art/node-041.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `denoise` | `FLOAT` | 0.0 to 1.0 |
| Optional | `sharpness` | `FLOAT` | 0.0 to 100.0 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-42"></a>

### Download and Load ISNet Model

Workflow ID `DownloadISNetModel` · Menu `ArtVenture/Segmentation`

![Download and Load ISNet Model · wiring diagram](../docs-cn/art/node-042.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Output 1 | `ISNET_MODEL` | `ISNET_MODEL` | — |

<a name="node-43"></a>

### Get SAM Embedding

Workflow ID `GetSAMEmbedding` · Menu `ArtVenture/Segmentation`

![Get SAM Embedding · wiring diagram](../docs-cn/art/node-043.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sam_model` | `AV_SAM_MODEL` | — |
| Required | `image` | `IMAGE` | Image batch |
| Optional | `device_mode` | `COMBO` | Dropdown |
| Output 1 | `SAM_EMBEDDING` | `SAM_EMBEDDING` | — |

<a name="node-44"></a>

### ISNet Loader

Workflow ID `ISNetLoader` · Menu `ArtVenture/Segmentation`

![ISNet Loader · wiring diagram](../docs-cn/art/node-044.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Output 1 | `ISNET_MODEL` | `ISNET_MODEL` | — |

<a name="node-45"></a>

### ISNet Segment

Workflow ID `ISNetSegment` · Menu `ArtVenture/Segmentation`

![ISNet Segment · wiring diagram](../docs-cn/art/node-045.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `threshold` | `FLOAT` | 0 to 1 |
| Optional | `device_mode` | `COMBO` | Dropdown |
| Optional | `enabled` | `BOOLEAN` | Boolean |
| Optional | `isnet_model` | `ISNET_MODEL` | — |
| Output 1 | `segmented` | `IMAGE` | Image batch |
| Output 2 | `mask` | `MASK` | Mask |

<a name="node-46"></a>

### SAM Embedding to Image

Workflow ID `SAMEmbeddingToImage` · Menu `ArtVenture/Segmentation`

![SAM Embedding to Image · wiring diagram](../docs-cn/art/node-046.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `embedding` | `SAM_EMBEDDING` | — |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-47"></a>

### SAM Loader

Workflow ID `AV_SAMLoader` · Menu `ArtVenture/Segmentation`

![SAM Loader · wiring diagram](../docs-cn/art/node-047.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Output 1 | `sam_model` | `AV_SAM_MODEL` | — |

<a name="node-48"></a>

### Aspect Ratio

Workflow ID `AspectRatioSelector` · Menu `ArtVenture/Utils`

![Aspect Ratio · wiring diagram](../docs-cn/art/node-048.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `aspect_ratio` | `COMBO` | Dropdown |
| Output 1 | `ratio` | `STRING` | Text |
| Output 2 | `width` | `INT` | Integer |
| Output 3 | `height` | `INT` | Integer |

<a name="node-49"></a>

### Boolean

Workflow ID `BooleanPrimitive` · Menu `ArtVenture/Utils`

![Boolean · wiring diagram](../docs-cn/art/node-049.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `BOOLEAN` | Boolean |
| Required | `reverse` | `BOOLEAN` | Boolean |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |
| Output 2 | `STRING` | `STRING` | Text |

<a name="node-50"></a>

### Checkpoint Name Selector

Workflow ID `CheckpointNameSelector` · Menu `ArtVenture/Utils`

![Checkpoint Name Selector · wiring diagram](../docs-cn/art/node-050.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ckpt_name` | `COMBO` | Dropdown |
| Output 1 | `ckpt_name` | `COMBO` | Dropdown |
| Output 2 | `ckpt_name_str` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)
