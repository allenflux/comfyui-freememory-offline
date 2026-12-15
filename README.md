# FreeMemory

简体中文 · [English](README.en.md)

## 简介

在工作流的指定位置触发内存清理，并将模型、CLIP、图像、潜变量或字符串继续传给下游。

**主要功能**

- 在工作流中指定清理内存的位置
- 通过 `aggressive` 切换清理力度
- 支持透传图像、模型、CLIP、潜变量和字符串

<a name="catalog"></a>

[查看全部 5 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>在图像处理阶段之间清理内存</summary>

将清理节点接在两个内存占用较高的阶段之间，选择与输入数据匹配的类型。处理图像时，可以直接将清理后的输出继续传给下游。

相关节点　[Free Memory (Image)](docs-cn/ports-01.md#node-2)

![在图像处理阶段之间清理内存](docs-cn/art/workflow.svg)

![Free Memory (Image) 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>常规清理后传递图像</summary>

将 `aggressive` 设为 `false`，用常规模式清理内存后将图像传给预览。

示例节点　[Free Memory (Image)](docs-cn/ports-01.md#node-2)

![常规清理后传递图像](docs-cn/art/node-002.svg)

</details>

## ComfyUI 工作流

此示例会改变显存或模型加载状态，建议在空闲实例中运行。

[常规清理后传递图像 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/178-freememory-image.json)

预览图尺寸应为 `96 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-freememory-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Free Memory (Image)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-freememory-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-FreeMemory](https://github.com/ShmuelRonen/ComfyUI-FreeMemory) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `1` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
