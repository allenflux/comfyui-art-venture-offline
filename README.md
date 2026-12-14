<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Art Venture · 为模型和文本编码器叠加多组微调权重"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/009-image-scale-down.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

组合多组 LoRA 与 ControlNet 设置，也可合并并保存 Checkpoint。若要在生成前整理提示词，还可配置语言模型接口，把对话结果接入后续工作流。

## 使用示例

![准备多组LoRA配置 → 连接模型和文本编码器 → 应用LoRA列表 → 输出更新后的模型](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.1.15**　·　**81** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-art-venture-offline@1.1.15 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **BLIP Caption**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [BLIP Caption](docs-cn/ports-01.md#node-1) | `BLIPCaption` | 3 / 5 | `STRING` |
| [BLIP Loader](docs-cn/ports-01.md#node-2) | `BLIPLoader` | 1 / 0 | `BLIP_MODEL` |
| [Download and Load BLIP Model](docs-cn/ports-01.md#node-3) | `DownloadAndLoadBlip` | 1 / 0 | `BLIP_MODEL` |
| [Load Image (as Mask) From URL](docs-cn/ports-01.md#node-4) | `LoadImageAsMaskFromUrl` | 2 / 1 | `MASK` |
| [Load Image From URL](docs-cn/ports-01.md#node-5) | `LoadImageFromUrl` | 1 / 2 | `IMAGE` · `MASK` · `BOOLEAN` |
| [LaMa Loader](docs-cn/ports-01.md#node-6) | `LoadLaMaModel` | 1 / 0 | `LAMA` |
| [LaMa Remove Object](docs-cn/ports-01.md#node-7) | `LaMaInpaint` | 2 / 2 | `IMAGE` |
| [Overlay Inpainted Image](docs-cn/ports-01.md#node-8) | `OverlayInpaintedImage` | 3 / 0 | `IMAGE` |
| [Overlay Inpainted Latent](docs-cn/ports-01.md#node-9) | `OverlayInpaintedLatent` | 3 / 0 | `LATENT` |
| [Prepare Image &amp; Mask for Inpaint](docs-cn/ports-01.md#node-10) | `PrepareImageAndMaskForInpaint` | 7 / 1 | `IMAGE` · `MASK` · `CROP_REGION` |
| [AWS Bedrock Claude API](docs-cn/ports-02.md#node-11) | `AV_AwsBedrockClaudeApi` | 5 / 0 | `LLM_API` |
| [AWS Bedrock Mistral API](docs-cn/ports-02.md#node-12) | `AV_AwsBedrockMistralApi` | 4 / 0 | `LLM_API` |
| [Claude API](docs-cn/ports-02.md#node-13) | `AV_ClaudeApi` | 3 / 0 | `LLM_API` |
| [Gemini API](docs-cn/ports-02.md#node-14) | `AV_GeminiApi` | 2 / 0 | `LLM_API` |
| [LLM API Config](docs-cn/ports-02.md#node-15) | `AV_LLMApiConfig` | 3 / 1 | `LLM_CONFIG` |
| [LLM Chat](docs-cn/ports-02.md#node-16) | `AV_LLMChat` | 4 / 0 | `STRING` · `IMAGE` |
| [LLM Completion](docs-cn/ports-02.md#node-17) | `AV_LLMCompletion` | 4 / 0 | `STRING` · `IMAGE` |
| [LLM Message](docs-cn/ports-02.md#node-18) | `AV_LLMMessage` | 2 / 5 | `LLM_MESSAGE` |
| [NanoBanana API Config](docs-cn/ports-02.md#node-19) | `AV_NanoBananaApiConfig` | 5 / 0 | `LLM_CONFIG` |
| [OpenAI API](docs-cn/ports-02.md#node-20) | `AV_OpenAIApi` | 2 / 0 | `LLM_API` |
| [OpenRouter API](docs-cn/ports-03.md#node-21) | `AV_OpenRouterApi` | 2 / 0 | `LLM_API` |
| [\[Deprecated\] ControlNet Preprocessor](docs-cn/ports-03.md#node-22) | `AV_ControlNetPreprocessor` | 3 / 2 | `IMAGE` · `STRING` |
| [ControlNet Loader](docs-cn/ports-03.md#node-23) | `AV_ControlNetEfficientLoader` | 5 / 4 | `CONDITIONING` |
| [ControlNet Loader](docs-cn/ports-03.md#node-24) | `AV_ControlNetLoader` | 1 / 2 | `CONTROL_NET` |
| [ControlNet Loader Adv.](docs-cn/ports-03.md#node-25) | `AV_ControlNetEfficientLoaderAdvanced` | 8 / 4 | `CONDITIONING` |
| [ControlNet Stacker](docs-cn/ports-03.md#node-26) | `AV_ControlNetEfficientStackerSimple` | 4 / 5 | `CONTROL_NET_STACK` |
| [ControlNet Stacker Adv.](docs-cn/ports-03.md#node-27) | `AV_ControlNetEfficientStacker` | 6 / 5 | `CONTROL_NET_STACK` |
| [Lora List Loader](docs-cn/ports-03.md#node-28) | `AV_LoraListLoader` | 3 / 0 | `MODEL` · `CLIP` |
| [Lora List Stacker](docs-cn/ports-03.md#node-29) | `AV_LoraListStacker` | 1 / 1 | `LORA_STACK` |
| [Lora Loader](docs-cn/ports-03.md#node-30) | `AV_LoraLoader` | 5 / 2 | `MODEL` · `CLIP` |
| [VAE Loader](docs-cn/ports-04.md#node-31) | `AV_VAELoader` | 1 / 1 | `VAE` |
| [\[Deprecated\] Checkpoint Merge](docs-cn/ports-04.md#node-32) | `AV_CheckpointMerge` | 3 / 0 | `MODEL` |
| [Checkpoint Save](docs-cn/ports-04.md#node-33) | `AV_CheckpointSave` | 4 / 1 | 执行终点 |
| [Checkpoint Models to Pipe](docs-cn/ports-04.md#node-34) | `AV_CheckpointModelsToParametersPipe` | 1 / 8 | `PIPE` |
| [Pipe to Checkpoint Models](docs-cn/ports-04.md#node-35) | `AV_ParametersPipeToCheckpointModels` | 1 / 0 | `PIPE` · `CHECKPOINT_NAME` · `VAE_NAME` … |
| [Pipe to Prompts](docs-cn/ports-04.md#node-36) | `AV_ParametersPipeToPrompts` | 1 / 0 | `PIPE` · `STRING` · `IMAGE` … |
| [Prompts to Pipe](docs-cn/ports-04.md#node-37) | `AV_PromptsToParametersPipe` | 2 / 3 | `PIPE` |
| [Color Blend](docs-cn/ports-04.md#node-38) | `ColorBlend` | 2 / 0 | `IMAGE` |
| [Color Correct](docs-cn/ports-04.md#node-39) | `ColorCorrect` | 7 / 0 | `IMAGE` |
| [KSampler Adv. Fooocus](docs-cn/ports-04.md#node-40) | `Fooocus_KSamplerAdvanced` | 13 / 1 | `LATENT` |
| [KSampler Fooocus](docs-cn/ports-05.md#node-41) | `Fooocus_KSampler` | 10 / 1 | `LATENT` |
| [Download and Load ISNet Model](docs-cn/ports-05.md#node-42) | `DownloadISNetModel` | 1 / 0 | `ISNET_MODEL` |
| [Get SAM Embedding](docs-cn/ports-05.md#node-43) | `GetSAMEmbedding` | 2 / 1 | `SAM_EMBEDDING` |
| [ISNet Loader](docs-cn/ports-05.md#node-44) | `ISNetLoader` | 1 / 0 | `ISNET_MODEL` |
| [ISNet Segment](docs-cn/ports-05.md#node-45) | `ISNetSegment` | 2 / 3 | `IMAGE` · `MASK` |
| [SAM Embedding to Image](docs-cn/ports-05.md#node-46) | `SAMEmbeddingToImage` | 1 / 0 | `IMAGE` |
| [SAM Loader](docs-cn/ports-05.md#node-47) | `AV_SAMLoader` | 1 / 0 | `AV_SAM_MODEL` |
| [Aspect Ratio](docs-cn/ports-05.md#node-48) | `AspectRatioSelector` | 1 / 0 | `STRING` · `INT` |
| [Boolean](docs-cn/ports-05.md#node-49) | `BooleanPrimitive` | 2 / 0 | `BOOLEAN` · `STRING` |
| [Checkpoint Name Selector](docs-cn/ports-05.md#node-50) | `CheckpointNameSelector` | 1 / 0 | `COMBO` · `STRING` |
| [Deep Danbooru Caption](docs-cn/ports-06.md#node-51) | `DeepDanbooruCaption` | 6 / 4 | `STRING` |
| [Dependencies Edit](docs-cn/ports-06.md#node-52) | `DependenciesEdit` | 1 / 8 | `DEPENDENCIES` |
| [Get Bool From JSON](docs-cn/ports-06.md#node-53) | `GetBoolFromJson` | 2 / 0 | `BOOLEAN` |
| [Get Float From JSON](docs-cn/ports-06.md#node-54) | `GetFloatFromJson` | 2 / 0 | `FLOAT` |
| [Get Int From JSON](docs-cn/ports-06.md#node-55) | `GetIntFromJson` | 2 / 0 | `INT` |
| [Get Object From JSON](docs-cn/ports-06.md#node-56) | `GetObjectFromJson` | 2 / 0 | `JSON` |
| [Get Text From JSON](docs-cn/ports-06.md#node-57) | `GetTextFromJson` | 2 / 0 | `STRING` |
| [Image Alpha Composite](docs-cn/ports-06.md#node-58) | `ImageAlphaComposite` | 2 / 0 | `IMAGE` |
| [Image Apply Channel](docs-cn/ports-06.md#node-59) | `ImageApplyChannel` | 3 / 0 | `IMAGE` |
| [Image Extract Channel](docs-cn/ports-06.md#node-60) | `ImageExtractChannel` | 2 / 0 | `MASK` |
| [Image Gaussian Blur](docs-cn/ports-07.md#node-61) | `ImageGaussianBlur` | 2 / 0 | `IMAGE` |
| [Image Muxer](docs-cn/ports-07.md#node-62) | `ImageMuxer` | 3 / 2 | `IMAGE` |
| [Load JSON From Text](docs-cn/ports-07.md#node-63) | `LoadJsonFromText` | 1 / 0 | `JSON` |
| [Load JSON From URL](docs-cn/ports-07.md#node-64) | `LoadJsonFromUrl` | 1 / 1 | `JSON` |
| [Merge Models](docs-cn/ports-07.md#node-65) | `MergeModels` | 3 / 0 | `MODEL` |
| [Number Scaler](docs-cn/ports-07.md#node-66) | `NumberScaler` | 5 / 0 | `FLOAT` |
| [QR Code Generator](docs-cn/ports-07.md#node-67) | `QRCodeGenerator` | 6 / 0 | `IMAGE` |
| [Random Float](docs-cn/ports-07.md#node-68) | `RandomFloat` | 2 / 0 | `FLOAT` · `STRING` |
| [Random Int](docs-cn/ports-07.md#node-69) | `RandomInt` | 2 / 0 | `INT` · `STRING` |
| [Repeat Images](docs-cn/ports-07.md#node-70) | `ImageRepeat` | 2 / 0 | `IMAGE` |
| [Scale Down](docs-cn/ports-08.md#node-71) | `ImageScaleDown` | 4 / 0 | `IMAGE` |
| [Scale Down By](docs-cn/ports-08.md#node-72) | `ImageScaleDownBy` | 2 / 0 | `IMAGE` |
| [Scale Down To Size](docs-cn/ports-08.md#node-73) | `ImageScaleDownToSize` | 3 / 0 | `IMAGE` |
| [Scale To Megapixels](docs-cn/ports-08.md#node-74) | `ImageScaleToMegapixels` | 2 / 1 | `IMAGE` |
| [SDXL Aspect Ratio](docs-cn/ports-08.md#node-75) | `SDXLAspectRatioSelector` | 1 / 0 | `STRING` · `INT` |
| [Seed Selector](docs-cn/ports-08.md#node-76) | `SeedSelector` | 3 / 0 | `INT` |
| [String to Int](docs-cn/ports-08.md#node-77) | `StringToInt` | 1 / 0 | `INT` |
| [String to Number](docs-cn/ports-08.md#node-78) | `StringToNumber` | 2 / 0 | `INT` · `FLOAT` |
| [Text Random Multiline](docs-cn/ports-08.md#node-79) | `TextRandomMultiline` | 3 / 0 | `STRING` |
| [Text Switch Case](docs-cn/ports-08.md#node-80) | `TextSwitchCase` | 4 / 0 | `STRING` |
| [SDXL Prompt Styler](docs-cn/ports-09.md#node-81) | `SDXLPromptStyler` | 4 / 1 | `STRING` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-art-venture-offline

Offline-ready, memory-guarded repackaging of [comfyui-art-venture](https://github.com/sipherxyz/comfyui-art-venture) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`30` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `1` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `3` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
