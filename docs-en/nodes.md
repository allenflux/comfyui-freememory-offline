# FreeMemory · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### Memory Management

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Free Memory (CLIP)](ports-01.md#node-1) | `FreeMemoryCLIP` | 2 / 0 | `CLIP` |
| [Free Memory (Image)](ports-01.md#node-2) | `FreeMemoryImage` | 2 / 0 | `IMAGE` |
| [Free Memory (Latent)](ports-01.md#node-3) | `FreeMemoryLatent` | 2 / 0 | `LATENT` |
| [Free Memory (Model)](ports-01.md#node-4) | `FreeMemoryModel` | 2 / 0 | `MODEL` |
| [Free Memory (String)](ports-01.md#node-5) | `FreeMemoryString` | 2 / 0 | `STRING` |
