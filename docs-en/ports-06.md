# Art Venture · Node reference

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `DeepDanbooruCaption` · Menu `ArtVenture/Utils`

![Deep Danbooru Caption · wiring diagram](../docs-cn/art/node-051.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `threshold` | `FLOAT` | 0 to 1 |
| Required | `sort_alpha` | `BOOLEAN` | Boolean |
| Required | `use_spaces` | `BOOLEAN` | Boolean |
| Required | `escape` | `BOOLEAN` | Boolean |
| Required | `filter_tags` | `STRING` | Text |
| Optional | `device_mode` | `COMBO` | Dropdown |
| Optional | `prefix` | `STRING` | Text |
| Optional | `suffix` | `STRING` | Text |
| Optional | `enabled` | `BOOLEAN` | Boolean |
| Output 1 | `caption` | `STRING` | List |

<a name="node-52"></a>

### Dependencies Edit

Workflow ID `DependenciesEdit` · Menu `ArtVenture/Utils`

![Dependencies Edit · wiring diagram](../docs-cn/art/node-052.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `dependencies` | `DEPENDENCIES` | — |
| Optional | `ckpt_name` | `COMBO` | Dropdown |
| Optional | `vae_name` | `COMBO` | Dropdown |
| Optional | `clip` | `CLIP` | Text encoder |
| Optional | `clip_skip` | `INT` | -24 to 0 |
| Optional | `positive` | `STRING` | Text |
| Optional | `negative` | `STRING` | Text |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Optional | `cnet_stack` | `CONTROL_NET_STACK` | — |
| Output 1 | `DEPENDENCIES` | `DEPENDENCIES` | — |

<a name="node-53"></a>

### Get Bool From JSON

Workflow ID `GetBoolFromJson` · Menu `ArtVenture/Utils`

![Get Bool From JSON · wiring diagram](../docs-cn/art/node-053.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `json` | `JSON` | — |
| Required | `key` | `STRING` | Text |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |

This node can serve as a workflow output.

<a name="node-54"></a>

### Get Float From JSON

Workflow ID `GetFloatFromJson` · Menu `ArtVenture/Utils`

![Get Float From JSON · wiring diagram](../docs-cn/art/node-054.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `json` | `JSON` | — |
| Required | `key` | `STRING` | Text |
| Output 1 | `FLOAT` | `FLOAT` | Float |

This node can serve as a workflow output.

<a name="node-55"></a>

### Get Int From JSON

Workflow ID `GetIntFromJson` · Menu `ArtVenture/Utils`

![Get Int From JSON · wiring diagram](../docs-cn/art/node-055.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `json` | `JSON` | — |
| Required | `key` | `STRING` | Text |
| Output 1 | `INT` | `INT` | Integer |

This node can serve as a workflow output.

<a name="node-56"></a>

### Get Object From JSON

Workflow ID `GetObjectFromJson` · Menu `ArtVenture/Utils`

![Get Object From JSON · wiring diagram](../docs-cn/art/node-056.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `json` | `JSON` | — |
| Required | `key` | `STRING` | Text |
| Output 1 | `JSON` | `JSON` | — |

This node can serve as a workflow output.

<a name="node-57"></a>

### Get Text From JSON

Workflow ID `GetTextFromJson` · Menu `ArtVenture/Utils`

![Get Text From JSON · wiring diagram](../docs-cn/art/node-057.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `json` | `JSON` | — |
| Required | `key` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-58"></a>

### Image Alpha Composite

Workflow ID `ImageAlphaComposite` · Menu `ArtVenture/Utils`

![Image Alpha Composite · wiring diagram](../docs-cn/art/node-058.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image_1` | `IMAGE` | Image batch |
| Required | `image_2` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-59"></a>

### Image Apply Channel

Workflow ID `ImageApplyChannel` · Menu `ArtVenture/Utils`

![Image Apply Channel · wiring diagram](../docs-cn/art/node-059.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `channel_data` | `MASK` | Mask |
| Required | `channel` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-60"></a>

### Image Extract Channel

Workflow ID `ImageExtractChannel` · Menu `ArtVenture/Utils`

![Image Extract Channel · wiring diagram](../docs-cn/art/node-060.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `channel` | `COMBO` | Dropdown |
| Output 1 | `channel_data` | `MASK` | Mask |

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)
