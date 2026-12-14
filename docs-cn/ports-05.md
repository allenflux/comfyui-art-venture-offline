# comfyui-art-venture · 接线图册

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

```mermaid
flowchart LR
    N["KSampler Fooocus"]
    A["model · MODEL<br/>seed · INT<br/>steps · INT<br/>cfg · FLOAT<br/>另有 6 项"] -->|必填| N
    B["sharpness · FLOAT"] -->|可选| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Download and Load ISNet Model"]
    A["model_name · COMBO"] -->|必填| N
    N -->|输出| Z["ISNET_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `ISNET_MODEL` | `ISNET_MODEL` | — |

<a name="node-43"></a>

### Get SAM Embedding

工作流标识 `GetSAMEmbedding`　·　菜单 `ArtVenture/Segmentation`

```mermaid
flowchart LR
    N["Get SAM Embedding"]
    A["sam_model · AV_SAM_MODEL<br/>image · IMAGE"] -->|必填| N
    B["device_mode · COMBO"] -->|可选| N
    N -->|输出| Z["SAM_EMBEDDING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sam_model` | `AV_SAM_MODEL` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 可选 | `device_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `SAM_EMBEDDING` | `SAM_EMBEDDING` | — |

<a name="node-44"></a>

### ISNet Loader

工作流标识 `ISNetLoader`　·　菜单 `ArtVenture/Segmentation`

```mermaid
flowchart LR
    N["ISNet Loader"]
    A["model_name · COMBO"] -->|必填| N
    N -->|输出| Z["ISNET_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `ISNET_MODEL` | `ISNET_MODEL` | — |

<a name="node-45"></a>

### ISNet Segment

工作流标识 `ISNetSegment`　·　菜单 `ArtVenture/Segmentation`

```mermaid
flowchart LR
    N["ISNet Segment"]
    A["images · IMAGE<br/>threshold · FLOAT"] -->|必填| N
    B["device_mode · COMBO<br/>enabled · BOOLEAN<br/>isnet_model · ISNET_MODEL"] -->|可选| N
    N -->|输出| Z["segmented · IMAGE<br/>mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["SAM Embedding to Image"]
    A["embedding · SAM_EMBEDDING"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `embedding` | `SAM_EMBEDDING` | — |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-47"></a>

### SAM Loader

工作流标识 `AV_SAMLoader`　·　菜单 `ArtVenture/Segmentation`

```mermaid
flowchart LR
    N["SAM Loader"]
    A["model_name · COMBO"] -->|必填| N
    N -->|输出| Z["sam_model · AV_SAM_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `sam_model` | `AV_SAM_MODEL` | — |

<a name="node-48"></a>

### Aspect Ratio

工作流标识 `AspectRatioSelector`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Aspect Ratio"]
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

<a name="node-49"></a>

### Boolean

工作流标识 `BooleanPrimitive`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Boolean"]
    A["value · BOOLEAN<br/>reverse · BOOLEAN"] -->|必填| N
    N -->|输出| Z["BOOLEAN<br/>STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `BOOLEAN` | 布尔值 |
| 必填 | `reverse` | `BOOLEAN` | 布尔值 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |
| 输出 2 | `STRING` | `STRING` | 文本 |

<a name="node-50"></a>

### Checkpoint Name Selector

工作流标识 `CheckpointNameSelector`　·　菜单 `ArtVenture/Utils`

```mermaid
flowchart LR
    N["Checkpoint Name Selector"]
    A["ckpt_name · COMBO"] -->|必填| N
    N -->|输出| Z["ckpt_name · COMBO<br/>ckpt_name_str · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ckpt_name` | `COMBO` | 下拉选项 |
| 输出 1 | `ckpt_name` | `COMBO` | 下拉选项 |
| 输出 2 | `ckpt_name_str` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)
