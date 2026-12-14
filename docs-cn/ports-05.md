# Art Venture · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `Fooocus_KSampler`　·　菜单 `ArtVenture/Sampling`

![KSampler Fooocus · 接线图](art/node-041.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `sharpness` | `FLOAT` | 0.0 ～ 100.0 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-42"></a>

### Download and Load ISNet Model

工作流标识 `DownloadISNetModel`　·　菜单 `ArtVenture/Segmentation`

![Download and Load ISNet Model · 接线图](art/node-042.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `ISNET_MODEL` | `ISNET_MODEL` | — |

<a name="node-43"></a>

### Get SAM Embedding

工作流标识 `GetSAMEmbedding`　·　菜单 `ArtVenture/Segmentation`

![Get SAM Embedding · 接线图](art/node-043.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sam_model` | `AV_SAM_MODEL` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 可选 | `device_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `SAM_EMBEDDING` | `SAM_EMBEDDING` | — |

<a name="node-44"></a>

### ISNet Loader

工作流标识 `ISNetLoader`　·　菜单 `ArtVenture/Segmentation`

![ISNet Loader · 接线图](art/node-044.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `ISNET_MODEL` | `ISNET_MODEL` | — |

<a name="node-45"></a>

### ISNet Segment

工作流标识 `ISNetSegment`　·　菜单 `ArtVenture/Segmentation`

![ISNet Segment · 接线图](art/node-045.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `threshold` | `FLOAT` | 0 ～ 1 |
| 可选 | `device_mode` | `COMBO` | 下拉选项 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 可选 | `isnet_model` | `ISNET_MODEL` | — |
| 输出 1 | `segmented` | `IMAGE` | 图像批次 |
| 输出 2 | `mask` | `MASK` | 遮罩 |

<a name="node-46"></a>

### SAM Embedding to Image

工作流标识 `SAMEmbeddingToImage`　·　菜单 `ArtVenture/Segmentation`

![SAM Embedding to Image · 接线图](art/node-046.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `embedding` | `SAM_EMBEDDING` | — |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-47"></a>

### SAM Loader

工作流标识 `AV_SAMLoader`　·　菜单 `ArtVenture/Segmentation`

![SAM Loader · 接线图](art/node-047.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `sam_model` | `AV_SAM_MODEL` | — |

<a name="node-48"></a>

### Aspect Ratio

工作流标识 `AspectRatioSelector`　·　菜单 `ArtVenture/Utils`

![Aspect Ratio · 接线图](art/node-048.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 输出 1 | `ratio` | `STRING` | 文本 |
| 输出 2 | `width` | `INT` | 整数 |
| 输出 3 | `height` | `INT` | 整数 |

<a name="node-49"></a>

### Boolean

工作流标识 `BooleanPrimitive`　·　菜单 `ArtVenture/Utils`

![Boolean · 接线图](art/node-049.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `BOOLEAN` | 布尔值 |
| 必填 | `reverse` | `BOOLEAN` | 布尔值 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |
| 输出 2 | `STRING` | `STRING` | 文本 |

<a name="node-50"></a>

### Checkpoint Name Selector

工作流标识 `CheckpointNameSelector`　·　菜单 `ArtVenture/Utils`

![Checkpoint Name Selector · 接线图](art/node-050.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ckpt_name` | `COMBO` | 下拉选项 |
| 输出 1 | `ckpt_name` | `COMBO` | 下拉选项 |
| 输出 2 | `ckpt_name_str` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)
