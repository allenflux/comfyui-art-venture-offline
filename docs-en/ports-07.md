# Art Venture · Node reference

[Node index](nodes.md) · [Previous](ports-06.md) · [Next](ports-08.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Image Gaussian Blur](#node-61) | `ImageGaussianBlur` | 2 / 0 | `IMAGE` |
| [Image Muxer](#node-62) | `ImageMuxer` | 3 / 2 | `IMAGE` |
| [Load JSON From Text](#node-63) | `LoadJsonFromText` | 1 / 0 | `JSON` |
| [Load JSON From URL](#node-64) | `LoadJsonFromUrl` | 1 / 1 | `JSON` |
| [Merge Models](#node-65) | `MergeModels` | 3 / 0 | `MODEL` |
| [Number Scaler](#node-66) | `NumberScaler` | 5 / 0 | `FLOAT` |
| [QR Code Generator](#node-67) | `QRCodeGenerator` | 6 / 0 | `IMAGE` |
| [Random Float](#node-68) | `RandomFloat` | 2 / 0 | `FLOAT` · `STRING` |
| [Random Int](#node-69) | `RandomInt` | 2 / 0 | `INT` · `STRING` |
| [Repeat Images](#node-70) | `ImageRepeat` | 2 / 0 | `IMAGE` |

<a name="node-61"></a>

### Image Gaussian Blur

Workflow ID `ImageGaussianBlur` · Menu `ArtVenture/Utils`

![Image Gaussian Blur · wiring diagram](../docs-cn/art/node-061.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `radius` | `INT` | 1 to 100 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-62"></a>

### Image Muxer

Workflow ID `ImageMuxer` · Menu `ArtVenture/Utils`

![Image Muxer · wiring diagram](../docs-cn/art/node-062.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image_1` | `IMAGE` | Image batch |
| Required | `image_2` | `IMAGE` | Image batch |
| Required | `input_selector` | `INT` | Integer |
| Optional | `image_3` | `IMAGE` | Image batch |
| Optional | `image_4` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-63"></a>

### Load JSON From Text

Workflow ID `LoadJsonFromText` · Menu `ArtVenture/Utils`

![Load JSON From Text · wiring diagram](../docs-cn/art/node-063.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `data` | `STRING` | Text |
| Output 1 | `JSON` | `JSON` | — |

<a name="node-64"></a>

### Load JSON From URL

Workflow ID `LoadJsonFromUrl` · Menu `ArtVenture/Utils`

![Load JSON From URL · wiring diagram](../docs-cn/art/node-064.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `url` | `STRING` | Text |
| Optional | `print_to_console` | `BOOLEAN` | Boolean |
| Output 1 | `JSON` | `JSON` | — |

<a name="node-65"></a>

### Merge Models

Workflow ID `MergeModels` · Menu `ArtVenture/Utils`

![Merge Models · wiring diagram](../docs-cn/art/node-065.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model1` | `MODEL` | Diffusion model |
| Required | `model2` | `MODEL` | Diffusion model |
| Required | `ratio` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-66"></a>

### Number Scaler

Workflow ID `NumberScaler` · Menu `ArtVenture/Utils`

![Number Scaler · wiring diagram](../docs-cn/art/node-066.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `min` | `FLOAT` | Float |
| Required | `max` | `FLOAT` | Float |
| Required | `scale_to_min` | `FLOAT` | Float |
| Required | `scale_to_max` | `FLOAT` | Float |
| Required | `value` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-67"></a>

### QR Code Generator

Workflow ID `QRCodeGenerator` · Menu `ArtVenture/Utils`

![QR Code Generator · wiring diagram](../docs-cn/art/node-067.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `size` | `INT` | 64 to 4096 |
| Required | `qr_version` | `INT` | 1 to 40 |
| Required | `error_correction` | `COMBO` | Dropdown |
| Required | `box_size` | `INT` | 1 to 100 |
| Required | `border` | `INT` | 0 to 100 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-68"></a>

### Random Float

Workflow ID `RandomFloat` · Menu `ArtVenture/Utils`

![Random Float · wiring diagram](../docs-cn/art/node-068.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `min` | `FLOAT` | Float |
| Required | `max` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |
| Output 2 | `STRING` | `STRING` | Text |

<a name="node-69"></a>

### Random Int

Workflow ID `RandomInt` · Menu `ArtVenture/Utils`

![Random Int · wiring diagram](../docs-cn/art/node-069.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `min` | `INT` | Integer |
| Required | `max` | `INT` | Integer |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `STRING` | `STRING` | Text |

<a name="node-70"></a>

### Repeat Images

Workflow ID `ImageRepeat` · Menu `ArtVenture/Utils`

![Repeat Images · wiring diagram](../docs-cn/art/node-070.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `amount` | `INT` | 1 to 1024 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-06.md) · [Next](ports-08.md)
