# comfyui-art-venture · 接线图册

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

```mermaid
flowchart LR
    N["Scale Down"]
    A["images · IMAGE<br/>width · INT<br/>height · INT<br/>crop · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Scale Down By"]
    A["images · IMAGE<br/>scale_by · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `scale_by` | `FLOAT` | 0.01 ～ 1.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-73"></a>

### Scale Down To Size

工作流标识 `ImageScaleDownToSize`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Scale Down To Size"]
    A["images · IMAGE<br/>size · INT<br/>mode · BOOLEAN"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `size` | `INT` | 1 ～ 8192 |
| 必填 | `mode` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-74"></a>

### Scale To Megapixels

工作流标识 `ImageScaleToMegapixels`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Scale To Megapixels"]
    A["images · IMAGE<br/>megapixels · FLOAT"] -->|必填| N
    B["upscale_model_opt · UPSCALE_MODEL"] -->|可选| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `megapixels` | `FLOAT` | 0.1 ～ 100 |
| 可选 | `upscale_model_opt` | `UPSCALE_MODEL` | — |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-75"></a>

### SDXL Aspect Ratio

工作流标识 `SDXLAspectRatioSelector`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["SDXL Aspect Ratio"]
    A["aspect_ratio · COMBO"] -->|必填| N
    N -->|输出| Z["ratio · STRING<br/>width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 输出 1 | `ratio` | `STRING` | 文本 |
| 输出 2 | `width` | `INT` | 整数 |
| 输出 3 | `height` | `INT` | 整数 |

<a name="node-76"></a>

### Seed Selector

工作流标识 `SeedSelector`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Seed Selector"]
    A["mode · BOOLEAN<br/>seed · INT<br/>fixed_seed · INT"] -->|必填| N
    N -->|输出| Z["seed · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `BOOLEAN` | 布尔值 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `fixed_seed` | `INT` | 整数 |
| 输出 1 | `seed` | `INT` | 整数 |

<a name="node-77"></a>

### String to Int

工作流标识 `StringToInt`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["String to Int"]
    A["string · STRING"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `string` | `STRING` | 文本 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-78"></a>

### String to Number

工作流标识 `StringToNumber`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["String to Number"]
    A["string · STRING<br/>rounding · COMBO"] -->|必填| N
    N -->|输出| Z["INT<br/>FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `string` | `STRING` | 文本 |
| 必填 | `rounding` | `COMBO` | 下拉选项 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-79"></a>

### Text Random Multiline

工作流标识 `TextRandomMultiline`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Text Random Multiline"]
    A["text · STRING<br/>amount · INT<br/>seed · INT"] -->|必填| N
    N -->|输出| Z["lines · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `amount` | `INT` | 1 ～ 1024 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `lines` | `STRING` | 列表 |

<a name="node-80"></a>

### Text Switch Case

工作流标识 `TextSwitchCase`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Text Switch Case"]
    A["switch_cases · STRING<br/>condition · STRING<br/>default_value · STRING<br/>delimiter · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `switch_cases` | `STRING` | 文本 |
| 必填 | `condition` | `STRING` | 文本 |
| 必填 | `default_value` | `STRING` | 文本 |
| 必填 | `delimiter` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)　·　[下一页](ports-09.md)
