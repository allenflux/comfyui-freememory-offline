# ComfyUI-FreeMemory · 接线图册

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

```mermaid
flowchart LR
    N["Free Memory (CLIP)"]
    A["clip · CLIP<br/>aggressive · BOOLEAN"] -->|必填| N
    N -->|输出| Z["CLIP"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `aggressive` | `BOOLEAN` | 布尔值 |
| 输出 1 | `CLIP` | `CLIP` | 文本编码器 |

<a name="node-2"></a>

### Free Memory (Image)

工作流标识 `FreeMemoryImage`　·　菜单 `Memory Management`

```mermaid
flowchart LR
    N["Free Memory (Image)"]
    A["image · IMAGE<br/>aggressive · BOOLEAN"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `aggressive` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### Free Memory (Latent)

工作流标识 `FreeMemoryLatent`　·　菜单 `Memory Management`

```mermaid
flowchart LR
    N["Free Memory (Latent)"]
    A["latent · LATENT<br/>aggressive · BOOLEAN"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `aggressive` | `BOOLEAN` | 布尔值 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-4"></a>

### Free Memory (Model)

工作流标识 `FreeMemoryModel`　·　菜单 `Memory Management`

```mermaid
flowchart LR
    N["Free Memory (Model)"]
    A["model · MODEL<br/>aggressive · BOOLEAN"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `aggressive` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-5"></a>

### Free Memory (String)

工作流标识 `FreeMemoryString`　·　菜单 `Memory Management`

```mermaid
flowchart LR
    N["Free Memory (String)"]
    A["string · STRING<br/>aggressive · BOOLEAN"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `string` | `STRING` | 文本 |
| 必填 | `aggressive` | `BOOLEAN` | 布尔值 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)
