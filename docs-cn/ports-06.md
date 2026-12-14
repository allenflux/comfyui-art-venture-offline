# Art Venture · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Deep Danbooru Caption](#node-51) | `DeepDanbooruCaption` | 6 / 4 | `STRING` |
| [Dependencies Edit](#node-52) | `DependenciesEdit` | 1 / 8 | `DEPENDENCIES` |
| [Get Bool From JSON](#node-53) | `GetBoolFromJson` | 2 / 0 | `BOOLEAN` |
| [Get Float From JSON](#node-54) | `GetFloatFromJson` | 2 / 0 | `FLOAT` |
| [Get Int From JSON](#node-55) | `GetIntFromJson` | 2 / 0 | `INT` |
| [Get Object From JSON](#node-56) | `GetObjectFromJson` | 2 / 0 | `JSON` |
| [Get Text From JSON](#node-57) | `GetTextFromJson` | 2 / 0 | `STRING` |
| [Image Alpha Composite](#node-58) | `ImageAlphaComposite` | 2 / 0 | `IMAGE` |
| [Image Apply Channel](#node-59) | `ImageApplyChannel` | 3 / 0 | `IMAGE` |
| [Image Extract Channel](#node-60) | `ImageExtractChannel` | 2 / 0 | `MASK` |

<a name="node-51"></a>

### Deep Danbooru Caption

工作流标识 `DeepDanbooruCaption`　·　菜单 `ArtVenture/Utils`

![Deep Danbooru Caption · 接线图](art/node-051.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `threshold` | `FLOAT` | 0 ～ 1 |
| 必填 | `sort_alpha` | `BOOLEAN` | 布尔值 |
| 必填 | `use_spaces` | `BOOLEAN` | 布尔值 |
| 必填 | `escape` | `BOOLEAN` | 布尔值 |
| 必填 | `filter_tags` | `STRING` | 文本 |
| 可选 | `device_mode` | `COMBO` | 下拉选项 |
| 可选 | `prefix` | `STRING` | 文本 |
| 可选 | `suffix` | `STRING` | 文本 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 输出 1 | `caption` | `STRING` | 列表 |

<a name="node-52"></a>

### Dependencies Edit

工作流标识 `DependenciesEdit`　·　菜单 `ArtVenture/Utils`

![Dependencies Edit · 接线图](art/node-052.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `dependencies` | `DEPENDENCIES` | — |
| 可选 | `ckpt_name` | `COMBO` | 下拉选项 |
| 可选 | `vae_name` | `COMBO` | 下拉选项 |
| 可选 | `clip` | `CLIP` | 文本编码器 |
| 可选 | `clip_skip` | `INT` | -24 ～ 0 |
| 可选 | `positive` | `STRING` | 文本 |
| 可选 | `negative` | `STRING` | 文本 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 可选 | `cnet_stack` | `CONTROL_NET_STACK` | — |
| 输出 1 | `DEPENDENCIES` | `DEPENDENCIES` | — |

<a name="node-53"></a>

### Get Bool From JSON

工作流标识 `GetBoolFromJson`　·　菜单 `ArtVenture/Utils`

![Get Bool From JSON · 接线图](art/node-053.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `json` | `JSON` | — |
| 必填 | `key` | `STRING` | 文本 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

可作为工作流执行终点。

<a name="node-54"></a>

### Get Float From JSON

工作流标识 `GetFloatFromJson`　·　菜单 `ArtVenture/Utils`

![Get Float From JSON · 接线图](art/node-054.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `json` | `JSON` | — |
| 必填 | `key` | `STRING` | 文本 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

可作为工作流执行终点。

<a name="node-55"></a>

### Get Int From JSON

工作流标识 `GetIntFromJson`　·　菜单 `ArtVenture/Utils`

![Get Int From JSON · 接线图](art/node-055.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `json` | `JSON` | — |
| 必填 | `key` | `STRING` | 文本 |
| 输出 1 | `INT` | `INT` | 整数 |

可作为工作流执行终点。

<a name="node-56"></a>

### Get Object From JSON

工作流标识 `GetObjectFromJson`　·　菜单 `ArtVenture/Utils`

![Get Object From JSON · 接线图](art/node-056.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `json` | `JSON` | — |
| 必填 | `key` | `STRING` | 文本 |
| 输出 1 | `JSON` | `JSON` | — |

可作为工作流执行终点。

<a name="node-57"></a>

### Get Text From JSON

工作流标识 `GetTextFromJson`　·　菜单 `ArtVenture/Utils`

![Get Text From JSON · 接线图](art/node-057.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `json` | `JSON` | — |
| 必填 | `key` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-58"></a>

### Image Alpha Composite

工作流标识 `ImageAlphaComposite`　·　菜单 `ArtVenture/Utils`

![Image Alpha Composite · 接线图](art/node-058.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_1` | `IMAGE` | 图像批次 |
| 必填 | `image_2` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-59"></a>

### Image Apply Channel

工作流标识 `ImageApplyChannel`　·　菜单 `ArtVenture/Utils`

![Image Apply Channel · 接线图](art/node-059.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `channel_data` | `MASK` | 遮罩 |
| 必填 | `channel` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-60"></a>

### Image Extract Channel

工作流标识 `ImageExtractChannel`　·　菜单 `ArtVenture/Utils`

![Image Extract Channel · 接线图](art/node-060.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `channel` | `COMBO` | 下拉选项 |
| 输出 1 | `channel_data` | `MASK` | 遮罩 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)
