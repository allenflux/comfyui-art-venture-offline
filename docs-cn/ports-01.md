# Art Venture · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [BLIP Caption](#node-1) | `BLIPCaption` | 3 / 5 | `STRING` |
| [BLIP Loader](#node-2) | `BLIPLoader` | 1 / 0 | `BLIP_MODEL` |
| [Download and Load BLIP Model](#node-3) | `DownloadAndLoadBlip` | 1 / 0 | `BLIP_MODEL` |
| [Load Image (as Mask) From URL](#node-4) | `LoadImageAsMaskFromUrl` | 2 / 1 | `MASK` |
| [Load Image From URL](#node-5) | `LoadImageFromUrl` | 1 / 2 | `IMAGE` · `MASK` · `BOOLEAN` |
| [LaMa Loader](#node-6) | `LoadLaMaModel` | 1 / 0 | `LAMA` |
| [LaMa Remove Object](#node-7) | `LaMaInpaint` | 2 / 2 | `IMAGE` |
| [Overlay Inpainted Image](#node-8) | `OverlayInpaintedImage` | 3 / 0 | `IMAGE` |
| [Overlay Inpainted Latent](#node-9) | `OverlayInpaintedLatent` | 3 / 0 | `LATENT` |
| [Prepare Image &amp; Mask for Inpaint](#node-10) | `PrepareImageAndMaskForInpaint` | 7 / 1 | `IMAGE` · `MASK` · `CROP_REGION` |

<a name="node-1"></a>

### BLIP Caption

工作流标识 `BLIPCaption`　·　菜单 `ArtVenture/Captioning`

![BLIP Caption · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `min_length` | `INT` | 0 ～ 200 |
| 必填 | `max_length` | `INT` | 0 ～ 200 |
| 可选 | `device_mode` | `COMBO` | 下拉选项 |
| 可选 | `prefix` | `STRING` | 文本 |
| 可选 | `suffix` | `STRING` | 文本 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 可选 | `blip_model` | `BLIP_MODEL` | — |
| 输出 1 | `caption` | `STRING` | 列表 |

<a name="node-2"></a>

### BLIP Loader

工作流标识 `BLIPLoader`　·　菜单 `ArtVenture/Captioning`

![BLIP Loader · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `BLIP_MODEL` | `BLIP_MODEL` | — |

<a name="node-3"></a>

### Download and Load BLIP Model

工作流标识 `DownloadAndLoadBlip`　·　菜单 `ArtVenture/Captioning`

![Download and Load BLIP Model · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `BLIP_MODEL` | `BLIP_MODEL` | — |

<a name="node-4"></a>

### Load Image (as Mask) From URL

工作流标识 `LoadImageAsMaskFromUrl`　·　菜单 `ArtVenture/Image`

![Load Image (as Mask) From URL · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `STRING` | 文本 |
| 必填 | `channel` | `COMBO` | 下拉选项 |
| 可选 | `output_mode` | `BOOLEAN` | 布尔值 |
| 输出 1 | `masks` | `MASK` | 列表 |

<a name="node-5"></a>

### Load Image From URL

工作流标识 `LoadImageFromUrl`　·　菜单 `ArtVenture/Image`

![Load Image From URL · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `STRING` | 文本 |
| 可选 | `keep_alpha_channel` | `BOOLEAN` | 布尔值 |
| 可选 | `output_mode` | `BOOLEAN` | 布尔值 |
| 输出 1 | `images` | `IMAGE` | 列表 |
| 输出 2 | `masks` | `MASK` | 列表 |
| 输出 3 | `has_image` | `BOOLEAN` | 布尔值 |

<a name="node-6"></a>

### LaMa Loader

工作流标识 `LoadLaMaModel`　·　菜单 `ArtVenture/Inpainting`

![LaMa Loader · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `LAMA` | `LAMA` | — |

<a name="node-7"></a>

### LaMa Remove Object

工作流标识 `LaMaInpaint`　·　菜单 `ArtVenture/Inpainting`

![LaMa Remove Object · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 可选 | `device_mode` | `COMBO` | 下拉选项 |
| 可选 | `lama_model` | `LAMA` | — |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-8"></a>

### Overlay Inpainted Image

工作流标识 `OverlayInpaintedImage`　·　菜单 `ArtVenture/Inpainting`

![Overlay Inpainted Image · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `inpainted` | `IMAGE` | 图像批次 |
| 必填 | `overlay_image` | `IMAGE` | 图像批次 |
| 必填 | `crop_region` | `CROP_REGION` | — |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-9"></a>

### Overlay Inpainted Latent

工作流标识 `OverlayInpaintedLatent`　·　菜单 `ArtVenture/Inpainting`

![Overlay Inpainted Latent · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `original` | `LATENT` | 潜空间样本 |
| 必填 | `inpainted` | `LATENT` | 潜空间样本 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-10"></a>

### Prepare Image &amp; Mask for Inpaint

工作流标识 `PrepareImageAndMaskForInpaint`　·　菜单 `ArtVenture/Inpainting`

![Prepare Image & Mask for Inpaint · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `mask_blur` | `INT` | 0 ～ 64 |
| 必填 | `inpaint_masked` | `BOOLEAN` | 布尔值 |
| 必填 | `mask_padding` | `INT` | 0 ～ 1024 |
| 必填 | `width` | `INT` | 0 ～ 2048 |
| 必填 | `height` | `INT` | 0 ～ 2048 |
| 可选 | `controlnet_image` | `IMAGE` | 图像批次 |
| 输出 1 | `inpaint_image` | `IMAGE` | 图像批次 |
| 输出 2 | `inpaint_mask` | `MASK` | 遮罩 |
| 输出 3 | `overlay_image` | `IMAGE` | 图像批次 |
| 输出 4 | `crop_region` | `CROP_REGION` | — |
| 输出 5 | `controlnet_image` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
