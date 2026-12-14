# comfyui-art-venture · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)　·　[下一页](ports-08.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `ImageGaussianBlur`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Image Gaussian Blur"]
    A["images · IMAGE<br/>radius · INT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `radius` | `INT` | 1 ～ 100 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-62"></a>

### Image Muxer

工作流标识 `ImageMuxer`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Image Muxer"]
    A["image_1 · IMAGE<br/>image_2 · IMAGE<br/>input_selector · INT"] -->|必填| N
    B["image_3 · IMAGE<br/>image_4 · IMAGE"] -->|可选| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_1` | `IMAGE` | 图像批次 |
| 必填 | `image_2` | `IMAGE` | 图像批次 |
| 必填 | `input_selector` | `INT` | 整数 |
| 可选 | `image_3` | `IMAGE` | 图像批次 |
| 可选 | `image_4` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-63"></a>

### Load JSON From Text

工作流标识 `LoadJsonFromText`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Load JSON From Text"]
    A["data · STRING"] -->|必填| N
    N -->|输出| Z["JSON"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `data` | `STRING` | 文本 |
| 输出 1 | `JSON` | `JSON` | — |

<a name="node-64"></a>

### Load JSON From URL

工作流标识 `LoadJsonFromUrl`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Load JSON From URL"]
    A["url · STRING"] -->|必填| N
    B["print_to_console · BOOLEAN"] -->|可选| N
    N -->|输出| Z["JSON"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `url` | `STRING` | 文本 |
| 可选 | `print_to_console` | `BOOLEAN` | 布尔值 |
| 输出 1 | `JSON` | `JSON` | — |

<a name="node-65"></a>

### Merge Models

工作流标识 `MergeModels`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Merge Models"]
    A["model1 · MODEL<br/>model2 · MODEL<br/>ratio · FLOAT"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model1` | `MODEL` | 扩散模型 |
| 必填 | `model2` | `MODEL` | 扩散模型 |
| 必填 | `ratio` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-66"></a>

### Number Scaler

工作流标识 `NumberScaler`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Number Scaler"]
    A["min · FLOAT<br/>max · FLOAT<br/>scale_to_min · FLOAT<br/>scale_to_max · FLOAT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `min` | `FLOAT` | 浮点数 |
| 必填 | `max` | `FLOAT` | 浮点数 |
| 必填 | `scale_to_min` | `FLOAT` | 浮点数 |
| 必填 | `scale_to_max` | `FLOAT` | 浮点数 |
| 必填 | `value` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-67"></a>

### QR Code Generator

工作流标识 `QRCodeGenerator`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["QR Code Generator"]
    A["text · STRING<br/>size · INT<br/>qr_version · INT<br/>error_correction · COMBO<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `size` | `INT` | 64 ～ 4096 |
| 必填 | `qr_version` | `INT` | 1 ～ 40 |
| 必填 | `error_correction` | `COMBO` | 下拉选项 |
| 必填 | `box_size` | `INT` | 1 ～ 100 |
| 必填 | `border` | `INT` | 0 ～ 100 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-68"></a>

### Random Float

工作流标识 `RandomFloat`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Random Float"]
    A["min · FLOAT<br/>max · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT<br/>STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `min` | `FLOAT` | 浮点数 |
| 必填 | `max` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `STRING` | `STRING` | 文本 |

<a name="node-69"></a>

### Random Int

工作流标识 `RandomInt`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Random Int"]
    A["min · INT<br/>max · INT"] -->|必填| N
    N -->|输出| Z["INT<br/>STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `min` | `INT` | 整数 |
| 必填 | `max` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `STRING` | `STRING` | 文本 |

<a name="node-70"></a>

### Repeat Images

工作流标识 `ImageRepeat`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Repeat Images"]
    A["images · IMAGE<br/>amount · INT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `amount` | `INT` | 1 ～ 1024 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)　·　[下一页](ports-08.md)
