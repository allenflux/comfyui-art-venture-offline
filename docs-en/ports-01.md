# Art Venture · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `BLIPCaption` · Menu `ArtVenture/Captioning`

![BLIP Caption · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `min_length` | `INT` | 0 to 200 |
| Required | `max_length` | `INT` | 0 to 200 |
| Optional | `device_mode` | `COMBO` | Dropdown |
| Optional | `prefix` | `STRING` | Text |
| Optional | `suffix` | `STRING` | Text |
| Optional | `enabled` | `BOOLEAN` | Boolean |
| Optional | `blip_model` | `BLIP_MODEL` | — |
| Output 1 | `caption` | `STRING` | List |

<a name="node-2"></a>

### BLIP Loader

Workflow ID `BLIPLoader` · Menu `ArtVenture/Captioning`

![BLIP Loader · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Output 1 | `BLIP_MODEL` | `BLIP_MODEL` | — |

<a name="node-3"></a>

### Download and Load BLIP Model

Workflow ID `DownloadAndLoadBlip` · Menu `ArtVenture/Captioning`

![Download and Load BLIP Model · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Output 1 | `BLIP_MODEL` | `BLIP_MODEL` | — |

<a name="node-4"></a>

### Load Image (as Mask) From URL

Workflow ID `LoadImageAsMaskFromUrl` · Menu `ArtVenture/Image`

![Load Image (as Mask) From URL · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `STRING` | Text |
| Required | `channel` | `COMBO` | Dropdown |
| Optional | `output_mode` | `BOOLEAN` | Boolean |
| Output 1 | `masks` | `MASK` | List |

<a name="node-5"></a>

### Load Image From URL

Workflow ID `LoadImageFromUrl` · Menu `ArtVenture/Image`

![Load Image From URL · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `STRING` | Text |
| Optional | `keep_alpha_channel` | `BOOLEAN` | Boolean |
| Optional | `output_mode` | `BOOLEAN` | Boolean |
| Output 1 | `images` | `IMAGE` | List |
| Output 2 | `masks` | `MASK` | List |
| Output 3 | `has_image` | `BOOLEAN` | Boolean |

<a name="node-6"></a>

### LaMa Loader

Workflow ID `LoadLaMaModel` · Menu `ArtVenture/Inpainting`

![LaMa Loader · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Output 1 | `LAMA` | `LAMA` | — |

<a name="node-7"></a>

### LaMa Remove Object

Workflow ID `LaMaInpaint` · Menu `ArtVenture/Inpainting`

![LaMa Remove Object · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Optional | `device_mode` | `COMBO` | Dropdown |
| Optional | `lama_model` | `LAMA` | — |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-8"></a>

### Overlay Inpainted Image

Workflow ID `OverlayInpaintedImage` · Menu `ArtVenture/Inpainting`

![Overlay Inpainted Image · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `inpainted` | `IMAGE` | Image batch |
| Required | `overlay_image` | `IMAGE` | Image batch |
| Required | `crop_region` | `CROP_REGION` | — |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-9"></a>

### Overlay Inpainted Latent

Workflow ID `OverlayInpaintedLatent` · Menu `ArtVenture/Inpainting`

![Overlay Inpainted Latent · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `original` | `LATENT` | Latent samples |
| Required | `inpainted` | `LATENT` | Latent samples |
| Required | `mask` | `MASK` | Mask |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-10"></a>

### Prepare Image &amp; Mask for Inpaint

Workflow ID `PrepareImageAndMaskForInpaint` · Menu `ArtVenture/Inpainting`

![Prepare Image & Mask for Inpaint · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Required | `mask_blur` | `INT` | 0 to 64 |
| Required | `inpaint_masked` | `BOOLEAN` | Boolean |
| Required | `mask_padding` | `INT` | 0 to 1024 |
| Required | `width` | `INT` | 0 to 2048 |
| Required | `height` | `INT` | 0 to 2048 |
| Optional | `controlnet_image` | `IMAGE` | Image batch |
| Output 1 | `inpaint_image` | `IMAGE` | Image batch |
| Output 2 | `inpaint_mask` | `MASK` | Mask |
| Output 3 | `overlay_image` | `IMAGE` | Image batch |
| Output 4 | `crop_region` | `CROP_REGION` | — |
| Output 5 | `controlnet_image` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Next](ports-02.md)
