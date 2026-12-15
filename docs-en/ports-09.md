# Art Venture · Node reference

[Node index](nodes.md) · [Previous](ports-08.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [SDXL Prompt Styler](#node-81) | `SDXLPromptStyler` | 4 / 1 | `STRING` |

<a name="node-81"></a>

### SDXL Prompt Styler

Workflow ID `SDXLPromptStyler` · Menu `utils`

![SDXL Prompt Styler · wiring diagram](../docs-cn/art/node-081.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text_positive` | `STRING` | Text |
| Required | `text_negative` | `STRING` | Text |
| Required | `style` | `COMBO` | Dropdown |
| Required | `log_prompt` | `COMBO` | Dropdown |
| Optional | `style_name` | `STRING` | Text |
| Output 1 | `positive_prompt_text_g` | `STRING` | Text |
| Output 2 | `negative_prompt_text_g` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-08.md)
