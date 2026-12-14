# comfyui-art-venture · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-08.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SDXL Prompt Styler](#node-81) | `SDXLPromptStyler` | 4 / 1 | `STRING` |

<a name="node-81"></a>

### SDXL Prompt Styler

工作流标识 `SDXLPromptStyler`　·　菜单 `utils`

```mermaid
flowchart LR
    N["SDXL Prompt Styler"]
    A["text_positive · STRING<br/>text_negative · STRING<br/>style · COMBO<br/>log_prompt · COMBO"] -->|必填| N
    B["style_name · STRING"] -->|可选| N
    N -->|输出| Z["positive_prompt_text_g · STRING<br/>negative_prompt_text_g · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text_positive` | `STRING` | 文本 |
| 必填 | `text_negative` | `STRING` | 文本 |
| 必填 | `style` | `COMBO` | 下拉选项 |
| 必填 | `log_prompt` | `COMBO` | 下拉选项 |
| 可选 | `style_name` | `STRING` | 文本 |
| 输出 1 | `positive_prompt_text_g` | `STRING` | 文本 |
| 输出 2 | `negative_prompt_text_g` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-08.md)
