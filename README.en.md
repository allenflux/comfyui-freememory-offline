# FreeMemory

[简体中文](README.md) · English

## About

Trigger memory cleanup between workflow stages while passing images, models, CLIP, latents or strings to the next node.

**Features**

- Trigger memory cleanup at a chosen point in the workflow
- Choose the cleanup level with `aggressive`
- Pass through images, models, CLIP, latents or strings

<a name="catalog"></a>

[Browse all 5 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Free memory between image processing stages</summary>

1. Connect the upstream image.
2. Choose the cleanup level.
3. Run cleanup and forward the image.
4. Continue processing the image.

Nodes · [Free Memory (Image)](docs-en/ports-01.md#node-2)

![Free memory between image processing stages (Chinese diagram)](docs-cn/art/workflow.svg)

![Free Memory (Image) wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Pass an image through memory cleanup</summary>

With `aggressive` set to `false`, standard memory cleanup runs before the image reaches the preview.

Example node · [Free Memory (Image)](docs-en/ports-01.md#node-2)

![Pass an image through memory cleanup](docs-cn/art/node-002.svg)

</details>

## ComfyUI workflow

Run this example on an idle instance. It changes memory or model state.

[Pass an image through memory cleanup · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/178-freememory-image.json)

The preview should measure `96 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-freememory-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Free Memory (Image)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
