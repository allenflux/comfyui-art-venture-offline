# Art Venture · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-08.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SDXL Prompt Styler](#node-81) | `SDXLPromptStyler` | 4 / 1 | `STRING` |

<a name="node-81"></a>

### SDXL Prompt Styler

工作流标识 `SDXLPromptStyler`　·　菜单 `utils`

![SDXL Prompt Styler · 接线图](art/node-081.svg)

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
