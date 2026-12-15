# FreeMemory · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Free Memory (CLIP)](#node-1) | `FreeMemoryCLIP` | 2 / 0 | `CLIP` |
| [Free Memory (Image)](#node-2) | `FreeMemoryImage` | 2 / 0 | `IMAGE` |
| [Free Memory (Latent)](#node-3) | `FreeMemoryLatent` | 2 / 0 | `LATENT` |
| [Free Memory (Model)](#node-4) | `FreeMemoryModel` | 2 / 0 | `MODEL` |
| [Free Memory (String)](#node-5) | `FreeMemoryString` | 2 / 0 | `STRING` |

<a name="node-1"></a>

### Free Memory (CLIP)

Workflow ID `FreeMemoryCLIP` · Menu `Memory Management`

![Free Memory (CLIP) · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `aggressive` | `BOOLEAN` | Boolean |
| Output 1 | `CLIP` | `CLIP` | Text encoder |

<a name="node-2"></a>

### Free Memory (Image)

Workflow ID `FreeMemoryImage` · Menu `Memory Management`

![Free Memory (Image) · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `aggressive` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-3"></a>

### Free Memory (Latent)

Workflow ID `FreeMemoryLatent` · Menu `Memory Management`

![Free Memory (Latent) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `aggressive` | `BOOLEAN` | Boolean |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-4"></a>

### Free Memory (Model)

Workflow ID `FreeMemoryModel` · Menu `Memory Management`

![Free Memory (Model) · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `aggressive` | `BOOLEAN` | Boolean |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-5"></a>

### Free Memory (String)

Workflow ID `FreeMemoryString` · Menu `Memory Management`

![Free Memory (String) · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `string` | `STRING` | Text |
| Required | `aggressive` | `BOOLEAN` | Boolean |
| Output 1 | `STRING` | `STRING` | Text |

[Node index](nodes.md)
