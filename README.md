# Art Venture

简体中文 · [English](README.en.md)

## 简介

组合多组 LoRA 与 ControlNet 设置，也可合并并保存 Checkpoint。

**主要功能**

- 通过列表将多组 LoRA 应用于模型和 CLIP
- 组合多组 ControlNet 设置
- 合并并保存基础模型权重

<a name="catalog"></a>

[查看全部 81 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>叠加多组 LoRA 权重</summary>

在列表里配置多组 LoRA，再将模型和文本编码器一起接入加载器。更换一组风格时，只需修改列表，后续编码与采样可以沿用原有连线。

相关节点　[Lora List Loader](docs-cn/ports-03.md#node-28)

![叠加多组 LoRA 权重](docs-cn/art/workflow.svg)

![Lora List Loader 接线图](docs-cn/art/node-028.svg)

</details>

<details>
<summary>图像等比缩小</summary>

把 `96 × 64` 的纯色图按 `scale_by=0.5` 等比缩小。

示例节点　[Scale Down By](docs-cn/ports-08.md#node-72)

![图像等比缩小](docs-cn/art/node-072.svg)

</details>

## ComfyUI 工作流

[图像等比缩小 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/009-image-scale-down.json)

预览图尺寸应为 `48 × 32` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-art-venture-offline@1.1.15 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Lora List Loader`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
