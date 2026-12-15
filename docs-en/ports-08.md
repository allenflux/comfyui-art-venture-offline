# Art Venture · Node reference

[Node index](nodes.md) · [Previous](ports-07.md) · [Next](ports-09.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Scale Down](#node-71) | `ImageScaleDown` | 4 / 0 | `IMAGE` |
| [Scale Down By](#node-72) | `ImageScaleDownBy` | 2 / 0 | `IMAGE` |
| [Scale Down To Size](#node-73) | `ImageScaleDownToSize` | 3 / 0 | `IMAGE` |
| [Scale To Megapixels](#node-74) | `ImageScaleToMegapixels` | 2 / 1 | `IMAGE` |
| [SDXL Aspect Ratio](#node-75) | `SDXLAspectRatioSelector` | 1 / 0 | `STRING` · `INT` |
| [Seed Selector](#node-76) | `SeedSelector` | 3 / 0 | `INT` |
| [String to Int](#node-77) | `StringToInt` | 1 / 0 | `INT` |
| [String to Number](#node-78) | `StringToNumber` | 2 / 0 | `INT` · `FLOAT` |
| [Text Random Multiline](#node-79) | `TextRandomMultiline` | 3 / 0 | `STRING` |
| [Text Switch Case](#node-80) | `TextSwitchCase` | 4 / 0 | `STRING` |

<a name="node-71"></a>

### Scale Down

Workflow ID `ImageScaleDown` · Menu `ArtVenture/Utils`

![Scale Down · wiring diagram](../docs-cn/art/node-071.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `width` | `INT` | 1 to 8192 |
| Required | `height` | `INT` | 1 to 8192 |
| Required | `crop` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-72"></a>

### Scale Down By

Workflow ID `ImageScaleDownBy` · Menu `ArtVenture/Utils`

![Scale Down By · wiring diagram](../docs-cn/art/node-072.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `scale_by` | `FLOAT` | 0.01 to 1.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-73"></a>

### Scale Down To Size

Workflow ID `ImageScaleDownToSize` · Menu `ArtVenture/Utils`

![Scale Down To Size · wiring diagram](../docs-cn/art/node-073.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `size` | `INT` | 1 to 8192 |
| Required | `mode` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-74"></a>

### Scale To Megapixels

Workflow ID `ImageScaleToMegapixels` · Menu `ArtVenture/Utils`

![Scale To Megapixels · wiring diagram](../docs-cn/art/node-074.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `megapixels` | `FLOAT` | 0.1 to 100 |
| Optional | `upscale_model_opt` | `UPSCALE_MODEL` | — |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-75"></a>

### SDXL Aspect Ratio

Workflow ID `SDXLAspectRatioSelector` · Menu `ArtVenture/Utils`

![SDXL Aspect Ratio · wiring diagram](../docs-cn/art/node-075.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `aspect_ratio` | `COMBO` | Dropdown |
| Output 1 | `ratio` | `STRING` | Text |
| Output 2 | `width` | `INT` | Integer |
| Output 3 | `height` | `INT` | Integer |

<a name="node-76"></a>

### Seed Selector

Workflow ID `SeedSelector` · Menu `ArtVenture/Utils`

![Seed Selector · wiring diagram](../docs-cn/art/node-076.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `BOOLEAN` | Boolean |
| Required | `seed` | `INT` | Integer |
| Required | `fixed_seed` | `INT` | Integer |
| Output 1 | `seed` | `INT` | Integer |

<a name="node-77"></a>

### String to Int

Workflow ID `StringToInt` · Menu `ArtVenture/Utils`

![String to Int · wiring diagram](../docs-cn/art/node-077.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `string` | `STRING` | Text |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-78"></a>

### String to Number

Workflow ID `StringToNumber` · Menu `ArtVenture/Utils`

![String to Number · wiring diagram](../docs-cn/art/node-078.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `string` | `STRING` | Text |
| Required | `rounding` | `COMBO` | Dropdown |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `FLOAT` | `FLOAT` | Float |

<a name="node-79"></a>

### Text Random Multiline

Workflow ID `TextRandomMultiline` · Menu `ArtVenture/Utils`

![Text Random Multiline · wiring diagram](../docs-cn/art/node-079.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `amount` | `INT` | 1 to 1024 |
| Required | `seed` | `INT` | Integer |
| Output 1 | `lines` | `STRING` | List |

<a name="node-80"></a>

### Text Switch Case

Workflow ID `TextSwitchCase` · Menu `ArtVenture/Utils`

![Text Switch Case · wiring diagram](../docs-cn/art/node-080.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `switch_cases` | `STRING` | Text |
| Required | `condition` | `STRING` | Text |
| Required | `default_value` | `STRING` | Text |
| Required | `delimiter` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-07.md) · [Next](ports-09.md)
