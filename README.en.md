# Art Venture

[简体中文](README.md) · English

## About

Apply multiple LoRAs, combine ControlNet settings and merge checkpoints. Optional language model integrations can prepare prompts before sampling.

**Features**

- Apply a list of LoRAs to a model and CLIP
- Stack multiple ControlNet configurations
- Merge and save checkpoints

<a name="catalog"></a>

[Browse all 81 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Apply a list of LoRAs</summary>

1. Prepare the LoRA configurations.
2. Connect the model and text encoder.
3. Apply the LoRA list.
4. Output the updated model.

Nodes · [Lora List Loader](docs-en/ports-03.md#node-28)

![Apply a list of LoRAs (Chinese diagram)](docs-cn/art/workflow.svg)

![Lora List Loader wiring diagram](docs-cn/art/node-028.svg)

</details>

<details>
<summary>Half-scale image</summary>

A `96 × 64` solid image is resized with `scale_by=0.5`.

Example node · [Scale Down By](docs-en/ports-08.md#node-72)

![Half-scale image](docs-cn/art/node-072.svg)

</details>

## ComfyUI workflow

[Half-scale image · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/009-image-scale-down.json)

The preview should measure `48 × 32` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-art-venture-offline@1.1.15 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Lora List Loader`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
