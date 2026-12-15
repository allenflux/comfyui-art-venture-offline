# Art Venture · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [ArtVenture/Captioning](#group-1) (3)
- [ArtVenture/Image](#group-2) (2)
- [ArtVenture/Inpainting](#group-3) (5)
- [ArtVenture/LLM](#group-4) (11)
- [ArtVenture/Loaders](#group-5) (10)
- [ArtVenture/Model Merging](#group-6) (2)
- [ArtVenture/Parameters](#group-7) (4)
- [ArtVenture/Post Processing](#group-8) (2)
- [ArtVenture/Sampling](#group-9) (2)
- [ArtVenture/Segmentation](#group-10) (6)
- [ArtVenture/Utils](#group-11) (33)
- [utils](#group-12) (1)

</details>

<a name="group-1"></a>

### ArtVenture/Captioning

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [BLIP Caption](ports-01.md#node-1) | `BLIPCaption` | 3 / 5 | `STRING` |
| [BLIP Loader](ports-01.md#node-2) | `BLIPLoader` | 1 / 0 | `BLIP_MODEL` |
| [Download and Load BLIP Model](ports-01.md#node-3) | `DownloadAndLoadBlip` | 1 / 0 | `BLIP_MODEL` |

<a name="group-2"></a>

### ArtVenture/Image

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Load Image (as Mask) From URL](ports-01.md#node-4) | `LoadImageAsMaskFromUrl` | 2 / 1 | `MASK` |
| [Load Image From URL](ports-01.md#node-5) | `LoadImageFromUrl` | 1 / 2 | `IMAGE` · `MASK` · `BOOLEAN` |

<a name="group-3"></a>

### ArtVenture/Inpainting

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [LaMa Loader](ports-01.md#node-6) | `LoadLaMaModel` | 1 / 0 | `LAMA` |
| [LaMa Remove Object](ports-01.md#node-7) | `LaMaInpaint` | 2 / 2 | `IMAGE` |
| [Overlay Inpainted Image](ports-01.md#node-8) | `OverlayInpaintedImage` | 3 / 0 | `IMAGE` |
| [Overlay Inpainted Latent](ports-01.md#node-9) | `OverlayInpaintedLatent` | 3 / 0 | `LATENT` |
| [Prepare Image &amp; Mask for Inpaint](ports-01.md#node-10) | `PrepareImageAndMaskForInpaint` | 7 / 1 | `IMAGE` · `MASK` · `CROP_REGION` |

<a name="group-4"></a>

### ArtVenture/LLM

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [AWS Bedrock Claude API](ports-02.md#node-11) | `AV_AwsBedrockClaudeApi` | 5 / 0 | `LLM_API` |
| [AWS Bedrock Mistral API](ports-02.md#node-12) | `AV_AwsBedrockMistralApi` | 4 / 0 | `LLM_API` |
| [Claude API](ports-02.md#node-13) | `AV_ClaudeApi` | 3 / 0 | `LLM_API` |
| [Gemini API](ports-02.md#node-14) | `AV_GeminiApi` | 2 / 0 | `LLM_API` |
| [LLM API Config](ports-02.md#node-15) | `AV_LLMApiConfig` | 3 / 1 | `LLM_CONFIG` |
| [LLM Chat](ports-02.md#node-16) | `AV_LLMChat` | 4 / 0 | `STRING` · `IMAGE` |
| [LLM Completion](ports-02.md#node-17) | `AV_LLMCompletion` | 4 / 0 | `STRING` · `IMAGE` |
| [LLM Message](ports-02.md#node-18) | `AV_LLMMessage` | 2 / 5 | `LLM_MESSAGE` |
| [NanoBanana API Config](ports-02.md#node-19) | `AV_NanoBananaApiConfig` | 5 / 0 | `LLM_CONFIG` |
| [OpenAI API](ports-02.md#node-20) | `AV_OpenAIApi` | 2 / 0 | `LLM_API` |
| [OpenRouter API](ports-03.md#node-21) | `AV_OpenRouterApi` | 2 / 0 | `LLM_API` |

<a name="group-5"></a>

### ArtVenture/Loaders

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [\[Deprecated\] ControlNet Preprocessor](ports-03.md#node-22) | `AV_ControlNetPreprocessor` | 3 / 2 | `IMAGE` · `STRING` |
| [ControlNet Loader](ports-03.md#node-23) | `AV_ControlNetEfficientLoader` | 5 / 4 | `CONDITIONING` |
| [ControlNet Loader](ports-03.md#node-24) | `AV_ControlNetLoader` | 1 / 2 | `CONTROL_NET` |
| [ControlNet Loader Adv.](ports-03.md#node-25) | `AV_ControlNetEfficientLoaderAdvanced` | 8 / 4 | `CONDITIONING` |
| [ControlNet Stacker](ports-03.md#node-26) | `AV_ControlNetEfficientStackerSimple` | 4 / 5 | `CONTROL_NET_STACK` |
| [ControlNet Stacker Adv.](ports-03.md#node-27) | `AV_ControlNetEfficientStacker` | 6 / 5 | `CONTROL_NET_STACK` |
| [Lora List Loader](ports-03.md#node-28) | `AV_LoraListLoader` | 3 / 0 | `MODEL` · `CLIP` |
| [Lora List Stacker](ports-03.md#node-29) | `AV_LoraListStacker` | 1 / 1 | `LORA_STACK` |
| [Lora Loader](ports-03.md#node-30) | `AV_LoraLoader` | 5 / 2 | `MODEL` · `CLIP` |
| [VAE Loader](ports-04.md#node-31) | `AV_VAELoader` | 1 / 1 | `VAE` |

<a name="group-6"></a>

### ArtVenture/Model Merging

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [\[Deprecated\] Checkpoint Merge](ports-04.md#node-32) | `AV_CheckpointMerge` | 3 / 0 | `MODEL` |
| [Checkpoint Save](ports-04.md#node-33) | `AV_CheckpointSave` | 4 / 1 | Output node |

<a name="group-7"></a>

### ArtVenture/Parameters

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Checkpoint Models to Pipe](ports-04.md#node-34) | `AV_CheckpointModelsToParametersPipe` | 1 / 8 | `PIPE` |
| [Pipe to Checkpoint Models](ports-04.md#node-35) | `AV_ParametersPipeToCheckpointModels` | 1 / 0 | `PIPE` · `CHECKPOINT_NAME` · `VAE_NAME` … |
| [Pipe to Prompts](ports-04.md#node-36) | `AV_ParametersPipeToPrompts` | 1 / 0 | `PIPE` · `STRING` · `IMAGE` … |
| [Prompts to Pipe](ports-04.md#node-37) | `AV_PromptsToParametersPipe` | 2 / 3 | `PIPE` |

<a name="group-8"></a>

### ArtVenture/Post Processing

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Color Blend](ports-04.md#node-38) | `ColorBlend` | 2 / 0 | `IMAGE` |
| [Color Correct](ports-04.md#node-39) | `ColorCorrect` | 7 / 0 | `IMAGE` |

<a name="group-9"></a>

### ArtVenture/Sampling

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [KSampler Adv. Fooocus](ports-04.md#node-40) | `Fooocus_KSamplerAdvanced` | 13 / 1 | `LATENT` |
| [KSampler Fooocus](ports-05.md#node-41) | `Fooocus_KSampler` | 10 / 1 | `LATENT` |

<a name="group-10"></a>

### ArtVenture/Segmentation

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Download and Load ISNet Model](ports-05.md#node-42) | `DownloadISNetModel` | 1 / 0 | `ISNET_MODEL` |
| [Get SAM Embedding](ports-05.md#node-43) | `GetSAMEmbedding` | 2 / 1 | `SAM_EMBEDDING` |
| [ISNet Loader](ports-05.md#node-44) | `ISNetLoader` | 1 / 0 | `ISNET_MODEL` |
| [ISNet Segment](ports-05.md#node-45) | `ISNetSegment` | 2 / 3 | `IMAGE` · `MASK` |
| [SAM Embedding to Image](ports-05.md#node-46) | `SAMEmbeddingToImage` | 1 / 0 | `IMAGE` |
| [SAM Loader](ports-05.md#node-47) | `AV_SAMLoader` | 1 / 0 | `AV_SAM_MODEL` |

<a name="group-11"></a>

### ArtVenture/Utils

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Aspect Ratio](ports-05.md#node-48) | `AspectRatioSelector` | 1 / 0 | `STRING` · `INT` |
| [Boolean](ports-05.md#node-49) | `BooleanPrimitive` | 2 / 0 | `BOOLEAN` · `STRING` |
| [Checkpoint Name Selector](ports-05.md#node-50) | `CheckpointNameSelector` | 1 / 0 | `COMBO` · `STRING` |
| [Deep Danbooru Caption](ports-06.md#node-51) | `DeepDanbooruCaption` | 6 / 4 | `STRING` |
| [Dependencies Edit](ports-06.md#node-52) | `DependenciesEdit` | 1 / 8 | `DEPENDENCIES` |
| [Get Bool From JSON](ports-06.md#node-53) | `GetBoolFromJson` | 2 / 0 | `BOOLEAN` |
| [Get Float From JSON](ports-06.md#node-54) | `GetFloatFromJson` | 2 / 0 | `FLOAT` |
| [Get Int From JSON](ports-06.md#node-55) | `GetIntFromJson` | 2 / 0 | `INT` |
| [Get Object From JSON](ports-06.md#node-56) | `GetObjectFromJson` | 2 / 0 | `JSON` |
| [Get Text From JSON](ports-06.md#node-57) | `GetTextFromJson` | 2 / 0 | `STRING` |
| [Image Alpha Composite](ports-06.md#node-58) | `ImageAlphaComposite` | 2 / 0 | `IMAGE` |
| [Image Apply Channel](ports-06.md#node-59) | `ImageApplyChannel` | 3 / 0 | `IMAGE` |
| [Image Extract Channel](ports-06.md#node-60) | `ImageExtractChannel` | 2 / 0 | `MASK` |
| [Image Gaussian Blur](ports-07.md#node-61) | `ImageGaussianBlur` | 2 / 0 | `IMAGE` |
| [Image Muxer](ports-07.md#node-62) | `ImageMuxer` | 3 / 2 | `IMAGE` |
| [Load JSON From Text](ports-07.md#node-63) | `LoadJsonFromText` | 1 / 0 | `JSON` |
| [Load JSON From URL](ports-07.md#node-64) | `LoadJsonFromUrl` | 1 / 1 | `JSON` |
| [Merge Models](ports-07.md#node-65) | `MergeModels` | 3 / 0 | `MODEL` |
| [Number Scaler](ports-07.md#node-66) | `NumberScaler` | 5 / 0 | `FLOAT` |
| [QR Code Generator](ports-07.md#node-67) | `QRCodeGenerator` | 6 / 0 | `IMAGE` |
| [Random Float](ports-07.md#node-68) | `RandomFloat` | 2 / 0 | `FLOAT` · `STRING` |
| [Random Int](ports-07.md#node-69) | `RandomInt` | 2 / 0 | `INT` · `STRING` |
| [Repeat Images](ports-07.md#node-70) | `ImageRepeat` | 2 / 0 | `IMAGE` |
| [Scale Down](ports-08.md#node-71) | `ImageScaleDown` | 4 / 0 | `IMAGE` |
| [Scale Down By](ports-08.md#node-72) | `ImageScaleDownBy` | 2 / 0 | `IMAGE` |
| [Scale Down To Size](ports-08.md#node-73) | `ImageScaleDownToSize` | 3 / 0 | `IMAGE` |
| [Scale To Megapixels](ports-08.md#node-74) | `ImageScaleToMegapixels` | 2 / 1 | `IMAGE` |
| [SDXL Aspect Ratio](ports-08.md#node-75) | `SDXLAspectRatioSelector` | 1 / 0 | `STRING` · `INT` |
| [Seed Selector](ports-08.md#node-76) | `SeedSelector` | 3 / 0 | `INT` |
| [String to Int](ports-08.md#node-77) | `StringToInt` | 1 / 0 | `INT` |
| [String to Number](ports-08.md#node-78) | `StringToNumber` | 2 / 0 | `INT` · `FLOAT` |
| [Text Random Multiline](ports-08.md#node-79) | `TextRandomMultiline` | 3 / 0 | `STRING` |
| [Text Switch Case](ports-08.md#node-80) | `TextSwitchCase` | 4 / 0 | `STRING` |

<a name="group-12"></a>

### utils

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [SDXL Prompt Styler](ports-09.md#node-81) | `SDXLPromptStyler` | 4 / 1 | `STRING` |
