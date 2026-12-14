# comfyui-art-venture · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [OpenRouter API](#node-21) | `AV_OpenRouterApi` | 2 / 0 | `LLM_API` |
| [\[Deprecated\] ControlNet Preprocessor](#node-22) | `AV_ControlNetPreprocessor` | 3 / 2 | `IMAGE` · `STRING` |
| [ControlNet Loader](#node-23) | `AV_ControlNetEfficientLoader` | 5 / 4 | `CONDITIONING` |
| [ControlNet Loader](#node-24) | `AV_ControlNetLoader` | 1 / 2 | `CONTROL_NET` |
| [ControlNet Loader Adv.](#node-25) | `AV_ControlNetEfficientLoaderAdvanced` | 8 / 4 | `CONDITIONING` |
| [ControlNet Stacker](#node-26) | `AV_ControlNetEfficientStackerSimple` | 4 / 5 | `CONTROL_NET_STACK` |
| [ControlNet Stacker Adv.](#node-27) | `AV_ControlNetEfficientStacker` | 6 / 5 | `CONTROL_NET_STACK` |
| [Lora List Loader](#node-28) | `AV_LoraListLoader` | 3 / 0 | `MODEL` · `CLIP` |
| [Lora List Stacker](#node-29) | `AV_LoraListStacker` | 1 / 1 | `LORA_STACK` |
| [Lora Loader](#node-30) | `AV_LoraLoader` | 5 / 2 | `MODEL` · `CLIP` |

<a name="node-21"></a>

### OpenRouter API

工作流标识 `AV_OpenRouterApi`　·　菜单 `ArtVenture/LLM`

```mermaid
flowchart LR
    N["OpenRouter API"]
    A["openrouter_api_key · STRING<br/>endpoint · STRING"] -->|必填| N
    N -->|输出| Z["LLM_API"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `openrouter_api_key` | `STRING` | 文本 |
| 必填 | `endpoint` | `STRING` | 文本 |
| 输出 1 | `LLM_API` | `LLM_API` | — |

<a name="node-22"></a>

### \[Deprecated\] ControlNet Preprocessor

工作流标识 `AV_ControlNetPreprocessor`　·　菜单 `ArtVenture/Loaders`

```mermaid
flowchart LR
    N["Deprecated  ControlNet Preprocessor"]
    A["image · IMAGE<br/>preprocessor · COMBO<br/>sd_version · COMBO"] -->|必填| N
    B["resolution · INT<br/>preprocessor_override · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>CNET_NAME · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `preprocessor` | `COMBO` | 下拉选项 |
| 必填 | `sd_version` | `COMBO` | 下拉选项 |
| 可选 | `resolution` | `INT` | 64 ～ 2048 |
| 可选 | `preprocessor_override` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `CNET_NAME` | `STRING` | 文本 |

<a name="node-23"></a>

### ControlNet Loader

工作流标识 `AV_ControlNetEfficientLoader`　·　菜单 `ArtVenture/Loaders`

```mermaid
flowchart LR
    N["ControlNet Loader"]
    A["control_net_name · COMBO<br/>conditioning · CONDITIONING<br/>image · IMAGE<br/>strength · FLOAT<br/>另有 1 项"] -->|必填| N
    B["control_net_override · STRING<br/>timestep_keyframe · TIMESTEP_KEYFRAME<br/>resolution · INT<br/>enabled · BOOLEAN"] -->|可选| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `preprocessor` | `COMBO` | 下拉选项 |
| 可选 | `control_net_override` | `STRING` | 文本 |
| 可选 | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `resolution` | `INT` | 64 ～ 2048 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-24"></a>

### ControlNet Loader

工作流标识 `AV_ControlNetLoader`　·　菜单 `ArtVenture/Loaders`

```mermaid
flowchart LR
    N["ControlNet Loader"]
    A["control_net_name · COMBO"] -->|必填| N
    B["control_net_override · STRING<br/>timestep_keyframe · TIMESTEP_KEYFRAME"] -->|可选| N
    N -->|输出| Z["CONTROL_NET"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 可选 | `control_net_override` | `STRING` | 文本 |
| 可选 | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-25"></a>

### ControlNet Loader Adv.

工作流标识 `AV_ControlNetEfficientLoaderAdvanced`　·　菜单 `ArtVenture/Loaders`

```mermaid
flowchart LR
    N["ControlNet Loader Adv."]
    A["control_net_name · COMBO<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>image · IMAGE<br/>另有 4 项"] -->|必填| N
    B["control_net_override · STRING<br/>timestep_keyframe · TIMESTEP_KEYFRAME<br/>resolution · INT<br/>enabled · BOOLEAN"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `preprocessor` | `COMBO` | 下拉选项 |
| 可选 | `control_net_override` | `STRING` | 文本 |
| 可选 | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `resolution` | `INT` | 64 ～ 2048 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |

<a name="node-26"></a>

### ControlNet Stacker

工作流标识 `AV_ControlNetEfficientStackerSimple`　·　菜单 `ArtVenture/Loaders`

```mermaid
flowchart LR
    N["ControlNet Stacker"]
    A["control_net_name · COMBO<br/>image · IMAGE<br/>strength · FLOAT<br/>preprocessor · COMBO"] -->|必填| N
    B["cnet_stack · CONTROL_NET_STACK<br/>control_net_override · STRING<br/>timestep_keyframe · TIMESTEP_KEYFRAME<br/>resolution · INT<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["CNET_STACK · CONTROL_NET_STACK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `preprocessor` | `COMBO` | 下拉选项 |
| 可选 | `cnet_stack` | `CONTROL_NET_STACK` | — |
| 可选 | `control_net_override` | `STRING` | 文本 |
| 可选 | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `resolution` | `INT` | 64 ～ 2048 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 输出 1 | `CNET_STACK` | `CONTROL_NET_STACK` | — |

<a name="node-27"></a>

### ControlNet Stacker Adv.

工作流标识 `AV_ControlNetEfficientStacker`　·　菜单 `ArtVenture/Loaders`

```mermaid
flowchart LR
    N["ControlNet Stacker Adv."]
    A["control_net_name · COMBO<br/>image · IMAGE<br/>strength · FLOAT<br/>start_percent · FLOAT<br/>另有 2 项"] -->|必填| N
    B["cnet_stack · CONTROL_NET_STACK<br/>control_net_override · STRING<br/>timestep_keyframe · TIMESTEP_KEYFRAME<br/>resolution · INT<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["CNET_STACK · CONTROL_NET_STACK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `preprocessor` | `COMBO` | 下拉选项 |
| 可选 | `cnet_stack` | `CONTROL_NET_STACK` | — |
| 可选 | `control_net_override` | `STRING` | 文本 |
| 可选 | `timestep_keyframe` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `resolution` | `INT` | 64 ～ 2048 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 输出 1 | `CNET_STACK` | `CONTROL_NET_STACK` | — |

<a name="node-28"></a>

### Lora List Loader

工作流标识 `AV_LoraListLoader`　·　菜单 `ArtVenture/Loaders`

```mermaid
flowchart LR
    N["Lora List Loader"]
    A["model · MODEL<br/>clip · CLIP<br/>data · STRING"] -->|必填| N
    N -->|输出| Z["MODEL<br/>CLIP"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `data` | `STRING` | 文本 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |

<a name="node-29"></a>

### Lora List Stacker

工作流标识 `AV_LoraListStacker`　·　菜单 `ArtVenture/Loaders`

```mermaid
flowchart LR
    N["Lora List Stacker"]
    A["data · STRING"] -->|必填| N
    B["lora_stack · LORA_STACK"] -->|可选| N
    N -->|输出| Z["LORA_STACK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `data` | `STRING` | 文本 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `LORA_STACK` | `LORA_STACK` | — |

<a name="node-30"></a>

### Lora Loader

工作流标识 `AV_LoraLoader`　·　菜单 `ArtVenture/Loaders`

```mermaid
flowchart LR
    N["Lora Loader"]
    A["model · MODEL<br/>clip · CLIP<br/>lora_name · COMBO<br/>strength_model · FLOAT<br/>另有 1 项"] -->|必填| N
    B["lora_override · STRING<br/>enabled · BOOLEAN"] -->|可选| N
    N -->|输出| Z["MODEL<br/>CLIP"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -100.0 ～ 100.0 |
| 必填 | `strength_clip` | `FLOAT` | -100.0 ～ 100.0 |
| 可选 | `lora_override` | `STRING` | 文本 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
