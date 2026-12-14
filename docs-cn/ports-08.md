# Art Venture · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)　·　[下一页](ports-09.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `ImageScaleDown`　·　菜单 `ArtVenture/Utils`

![Scale Down · 接线图](art/node-071.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `width` | `INT` | 1 ～ 8192 |
| 必填 | `height` | `INT` | 1 ～ 8192 |
| 必填 | `crop` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-72"></a>

### Scale Down By

工作流标识 `ImageScaleDownBy`　·　菜单 `ArtVenture/Utils`

![Scale Down By · 接线图](art/node-072.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `scale_by` | `FLOAT` | 0.01 ～ 1.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-73"></a>

### Scale Down To Size

工作流标识 `ImageScaleDownToSize`　·　菜单 `ArtVenture/Utils`

![Scale Down To Size · 接线图](art/node-073.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `size` | `INT` | 1 ～ 8192 |
| 必填 | `mode` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-74"></a>

### Scale To Megapixels

工作流标识 `ImageScaleToMegapixels`　·　菜单 `ArtVenture/Utils`

![Scale To Megapixels · 接线图](art/node-074.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `megapixels` | `FLOAT` | 0.1 ～ 100 |
| 可选 | `upscale_model_opt` | `UPSCALE_MODEL` | — |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-75"></a>

### SDXL Aspect Ratio

工作流标识 `SDXLAspectRatioSelector`　·　菜单 `ArtVenture/Utils`

![SDXL Aspect Ratio · 接线图](art/node-075.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 输出 1 | `ratio` | `STRING` | 文本 |
| 输出 2 | `width` | `INT` | 整数 |
| 输出 3 | `height` | `INT` | 整数 |

<a name="node-76"></a>

### Seed Selector

工作流标识 `SeedSelector`　·　菜单 `ArtVenture/Utils`

![Seed Selector · 接线图](art/node-076.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `BOOLEAN` | 布尔值 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `fixed_seed` | `INT` | 整数 |
| 输出 1 | `seed` | `INT` | 整数 |

<a name="node-77"></a>

### String to Int

工作流标识 `StringToInt`　·　菜单 `ArtVenture/Utils`

![String to Int · 接线图](art/node-077.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `string` | `STRING` | 文本 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-78"></a>

### String to Number

工作流标识 `StringToNumber`　·　菜单 `ArtVenture/Utils`

![String to Number · 接线图](art/node-078.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `string` | `STRING` | 文本 |
| 必填 | `rounding` | `COMBO` | 下拉选项 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-79"></a>

### Text Random Multiline

工作流标识 `TextRandomMultiline`　·　菜单 `ArtVenture/Utils`

![Text Random Multiline · 接线图](art/node-079.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `amount` | `INT` | 1 ～ 1024 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `lines` | `STRING` | 列表 |

<a name="node-80"></a>

### Text Switch Case

工作流标识 `TextSwitchCase`　·　菜单 `ArtVenture/Utils`

![Text Switch Case · 接线图](art/node-080.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `switch_cases` | `STRING` | 文本 |
| 必填 | `condition` | `STRING` | 文本 |
| 必填 | `default_value` | `STRING` | 文本 |
| 必填 | `delimiter` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)　·　[下一页](ports-09.md)
