# comfyui-art-venture · 接线图册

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

```mermaid
flowchart LR
    N["BLIP Caption"]
    A["image · IMAGE<br/>min_length · INT<br/>max_length · INT"] -->|必填| N
    B["device_mode · COMBO<br/>prefix · STRING<br/>suffix · STRING<br/>enabled · BOOLEAN<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["caption · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["BLIP Loader"]
    A["model_name · COMBO"] -->|必填| N
    N -->|输出| Z["BLIP_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `BLIP_MODEL` | `BLIP_MODEL` | — |

<a name="node-3"></a>

### Download and Load BLIP Model

工作流标识 `DownloadAndLoadBlip`　·　菜单 `ArtVenture/Captioning`

```mermaid
flowchart LR
    N["Download and Load BLIP Model"]
    A["model_name · COMBO"] -->|必填| N
    N -->|输出| Z["BLIP_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `BLIP_MODEL` | `BLIP_MODEL` | — |

<a name="node-4"></a>

### Load Image (as Mask) From URL

工作流标识 `LoadImageAsMaskFromUrl`　·　菜单 `ArtVenture/Image`

```mermaid
flowchart LR
    N["Load Image (as Mask) From URL"]
    A["image · STRING<br/>channel · COMBO"] -->|必填| N
    B["output_mode · BOOLEAN"] -->|可选| N
    N -->|输出| Z["masks · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `STRING` | 文本 |
| 必填 | `channel` | `COMBO` | 下拉选项 |
| 可选 | `output_mode` | `BOOLEAN` | 布尔值 |
| 输出 1 | `masks` | `MASK` | 列表 |

<a name="node-5"></a>

### Load Image From URL

工作流标识 `LoadImageFromUrl`　·　菜单 `ArtVenture/Image`

```mermaid
flowchart LR
    N["Load Image From URL"]
    A["image · STRING"] -->|必填| N
    B["keep_alpha_channel · BOOLEAN<br/>output_mode · BOOLEAN"] -->|可选| N
    N -->|输出| Z["images · IMAGE<br/>masks · MASK<br/>has_image · BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["LaMa Loader"]
    A["model_name · COMBO"] -->|必填| N
    N -->|输出| Z["LAMA"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `LAMA` | `LAMA` | — |

<a name="node-7"></a>

### LaMa Remove Object

工作流标识 `LaMaInpaint`　·　菜单 `ArtVenture/Inpainting`

```mermaid
flowchart LR
    N["LaMa Remove Object"]
    A["image · IMAGE<br/>mask · MASK"] -->|必填| N
    B["device_mode · COMBO<br/>lama_model · LAMA"] -->|可选| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Overlay Inpainted Image"]
    A["inpainted · IMAGE<br/>overlay_image · IMAGE<br/>crop_region · CROP_REGION"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `inpainted` | `IMAGE` | 图像批次 |
| 必填 | `overlay_image` | `IMAGE` | 图像批次 |
| 必填 | `crop_region` | `CROP_REGION` | — |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-9"></a>

### Overlay Inpainted Latent

工作流标识 `OverlayInpaintedLatent`　·　菜单 `ArtVenture/Inpainting`

```mermaid
flowchart LR
    N["Overlay Inpainted Latent"]
    A["original · LATENT<br/>inpainted · LATENT<br/>mask · MASK"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `original` | `LATENT` | 潜空间样本 |
| 必填 | `inpainted` | `LATENT` | 潜空间样本 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-10"></a>

### Prepare Image &amp; Mask for Inpaint

工作流标识 `PrepareImageAndMaskForInpaint`　·　菜单 `ArtVenture/Inpainting`

```mermaid
flowchart LR
    N["Prepare Image   Mask for Inpaint"]
    A["image · IMAGE<br/>mask · MASK<br/>mask_blur · INT<br/>inpaint_masked · BOOLEAN<br/>另有 3 项"] -->|必填| N
    B["controlnet_image · IMAGE"] -->|可选| N
    N -->|输出| Z["inpaint_image · IMAGE<br/>inpaint_mask · MASK<br/>overlay_image · IMAGE<br/>crop_region · CROP_REGION<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
