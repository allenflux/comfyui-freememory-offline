# FreeMemory · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Free Memory (CLIP)](#node-1) | `FreeMemoryCLIP` | 2 / 0 | `CLIP` |
| [Free Memory (Image)](#node-2) | `FreeMemoryImage` | 2 / 0 | `IMAGE` |
| [Free Memory (Latent)](#node-3) | `FreeMemoryLatent` | 2 / 0 | `LATENT` |
| [Free Memory (Model)](#node-4) | `FreeMemoryModel` | 2 / 0 | `MODEL` |
| [Free Memory (String)](#node-5) | `FreeMemoryString` | 2 / 0 | `STRING` |

<a name="node-1"></a>

### Free Memory (CLIP)

工作流标识 `FreeMemoryCLIP`　·　菜单 `Memory Management`

![Free Memory (CLIP) · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `aggressive` | `BOOLEAN` | 布尔值 |
| 输出 1 | `CLIP` | `CLIP` | 文本编码器 |

<a name="node-2"></a>

### Free Memory (Image)

工作流标识 `FreeMemoryImage`　·　菜单 `Memory Management`

![Free Memory (Image) · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `aggressive` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### Free Memory (Latent)

工作流标识 `FreeMemoryLatent`　·　菜单 `Memory Management`

![Free Memory (Latent) · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `aggressive` | `BOOLEAN` | 布尔值 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-4"></a>

### Free Memory (Model)

工作流标识 `FreeMemoryModel`　·　菜单 `Memory Management`

![Free Memory (Model) · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `aggressive` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-5"></a>

### Free Memory (String)

工作流标识 `FreeMemoryString`　·　菜单 `Memory Management`

![Free Memory (String) · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `string` | `STRING` | 文本 |
| 必填 | `aggressive` | `BOOLEAN` | 布尔值 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)
