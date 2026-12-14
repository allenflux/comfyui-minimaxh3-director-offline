# ComfyUI\_MiniMaxH3\_Director · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMax H3 Finite Audio Tail Trim (Internal)](#node-1) | `MiniMaxH3FiniteAudioTrimTail` | 2 / 0 | `AUDIO` |
| [MiniMax H3 Finite Latent Continuation (Internal)](#node-2) | `MiniMaxH3FiniteLatentContinuation` | 7 / 4 | `CONDITIONING` · `LATENT` · `INT` … |
| [MiniMax H3 Finite Output Trim (Internal)](#node-3) | `MiniMaxH3FiniteOutputTrim` | 3 / 0 | `IMAGE` · `AUDIO` |
| [MiniMax H3 Finite Segment Finalize (Internal)](#node-4) | `MiniMaxH3FiniteSegmentFinalize` | 5 / 2 | `LATENT` · `IMAGE` · `AUDIO` |
| [MiniMax H3 Lock Audio Latent (Internal)](#node-5) | `MiniMaxH3LockAudioLatent` | 2 / 0 | `LATENT` |
| [MiniMax H3 Locked Audio Master (Internal)](#node-6) | `MiniMaxH3LockedAudioMaster` | 1 / 0 | `AUDIO` |
| [MiniMax H3 Locked Audio Slice (Internal)](#node-7) | `MiniMaxH3LockedAudioSlice` | 1 / 0 | `AUDIO` |
| [MiniMax H3 Silent Audio Master (Internal)](#node-8) | `MiniMaxH3SilentAudioMaster` | 1 / 0 | `AUDIO` |
| [MiniMax H3 Silent Audio Slice (Internal)](#node-9) | `MiniMaxH3SilentAudioSlice` | 1 / 0 | `AUDIO` |
| [MiniMax H3 Finite Segment Sampler](#node-10) | `MiniMaxH3FiniteSegmentSampler` | 10 / 0 | `LATENT` · `IMAGE` · `AUDIO` … |

<a name="node-1"></a>

### MiniMax H3 Finite Audio Tail Trim (Internal)

工作流标识 `MiniMaxH3FiniteAudioTrimTail`　·　菜单 `MiniMax H3/Internal`

```mermaid
flowchart LR
    N["MiniMax H3 Finite Audio Tail Trim (Internal)"]
    A["audio · AUDIO<br/>overlap_frames · INT"] -->|必填| N
    N -->|输出| Z["Trimmed Audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `audio` | `AUDIO` | 音频 |
| 必填 | `overlap_frames` | `INT` | 1 ～ 3592 |
| 输出 1 | `Trimmed Audio` | `AUDIO` | 音频 |

<a name="node-2"></a>

### MiniMax H3 Finite Latent Continuation (Internal)

工作流标识 `MiniMaxH3FiniteLatentContinuation`　·　菜单 `MiniMax H3/Internal`

```mermaid
flowchart LR
    N["MiniMax H3 Finite Latent Continuation (Internal)"]
    A["positive · CONDITIONING<br/>target_latent · LATENT<br/>iteration · INT<br/>overlap_frames · INT<br/>另有 3 项"] -->|必填| N
    B["previous_latent · LATENT<br/>previous_images · IMAGE<br/>vae · VAE<br/>audio_vae · VAE"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>Target Latent · LATENT<br/>Actual Overlap Frames · INT<br/>Sampling Model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `target_latent` | `LATENT` | 潜空间样本 |
| 必填 | `iteration` | `INT` | 接线输入 |
| 必填 | `overlap_frames` | `INT` | 0 ～ 3592 |
| 必填 | `continue_audio_latent` | `BOOLEAN` | 布尔值 |
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 可选 | `previous_latent` | `LATENT` | 潜空间样本 |
| 可选 | `previous_images` | `IMAGE` | 图像批次 |
| 可选 | `vae` | `VAE` | 图像编解码器 |
| 可选 | `audio_vae` | `VAE` | 图像编解码器 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `Target Latent` | `LATENT` | 潜空间样本 |
| 输出 3 | `Actual Overlap Frames` | `INT` | 整数 |
| 输出 4 | `Sampling Model` | `MODEL` | 扩散模型 |

<a name="node-3"></a>

### MiniMax H3 Finite Output Trim (Internal)

工作流标识 `MiniMaxH3FiniteOutputTrim`　·　菜单 `MiniMax H3/Internal`

```mermaid
flowchart LR
    N["MiniMax H3 Finite Output Trim (Internal)"]
    A["images · IMAGE<br/>audio · AUDIO<br/>output_frames · INT"] -->|必填| N
    N -->|输出| Z["Trimmed Frames · IMAGE<br/>Trimmed Audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `audio` | `AUDIO` | 音频 |
| 必填 | `output_frames` | `INT` | 接线输入 |
| 输出 1 | `Trimmed Frames` | `IMAGE` | 图像批次 |
| 输出 2 | `Trimmed Audio` | `AUDIO` | 音频 |

<a name="node-4"></a>

### MiniMax H3 Finite Segment Finalize (Internal)

工作流标识 `MiniMaxH3FiniteSegmentFinalize`　·　菜单 `MiniMax H3/Internal`

```mermaid
flowchart LR
    N["MiniMax H3 Finite Segment Finalize (Internal)"]
    A["sampled_latent · LATENT<br/>images · IMAGE<br/>iteration · INT<br/>overlap_frames · INT<br/>另有 1 项"] -->|必填| N
    B["audio · AUDIO<br/>accumulated_images · IMAGE"] -->|可选| N
    N -->|输出| Z["Complete Latent · LATENT<br/>Deduplicated Frames · IMAGE<br/>Deduplicated Audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sampled_latent` | `LATENT` | 潜空间样本 |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `iteration` | `INT` | 接线输入 |
| 必填 | `overlap_frames` | `INT` | 0 ～ 3592 |
| 必填 | `trim_audio_head` | `BOOLEAN` | 布尔值 |
| 可选 | `audio` | `AUDIO` | 音频 |
| 可选 | `accumulated_images` | `IMAGE` | 图像批次 |
| 输出 1 | `Complete Latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `Deduplicated Frames` | `IMAGE` | 图像批次 |
| 输出 3 | `Deduplicated Audio` | `AUDIO` | 音频 |

<a name="node-5"></a>

### MiniMax H3 Lock Audio Latent (Internal)

工作流标识 `MiniMaxH3LockAudioLatent`　·　菜单 `MiniMax H3/Internal`

```mermaid
flowchart LR
    N["MiniMax H3 Lock Audio Latent (Internal)"]
    A["target_latent · LATENT<br/>audio_latent · LATENT"] -->|必填| N
    N -->|输出| Z["Locked AV Latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `target_latent` | `LATENT` | 潜空间样本 |
| 必填 | `audio_latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `Locked AV Latent` | `LATENT` | 潜空间样本 |

<a name="node-6"></a>

### MiniMax H3 Locked Audio Master (Internal)

工作流标识 `MiniMaxH3LockedAudioMaster`　·　菜单 `MiniMax H3/Internal`

```mermaid
flowchart LR
    N["MiniMax H3 Locked Audio Master (Internal)"]
    A["finite_plan · MINIMAX_H3_FINITE_SEGMENT_PLAN"] -->|必填| N
    N -->|输出| Z["Original Audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| 输出 1 | `Original Audio` | `AUDIO` | 音频 |

<a name="node-7"></a>

### MiniMax H3 Locked Audio Slice (Internal)

工作流标识 `MiniMaxH3LockedAudioSlice`　·　菜单 `MiniMax H3/Internal`

```mermaid
flowchart LR
    N["MiniMax H3 Locked Audio Slice (Internal)"]
    A["plan · MINIMAX_H3_TIMELINE_PLAN"] -->|必填| N
    N -->|输出| Z["Locked Audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| 输出 1 | `Locked Audio` | `AUDIO` | 音频 |

<a name="node-8"></a>

### MiniMax H3 Silent Audio Master (Internal)

工作流标识 `MiniMaxH3SilentAudioMaster`　·　菜单 `MiniMax H3/Internal`

```mermaid
flowchart LR
    N["MiniMax H3 Silent Audio Master (Internal)"]
    A["finite_plan · MINIMAX_H3_FINITE_SEGMENT_PLAN"] -->|必填| N
    N -->|输出| Z["Silent Audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| 输出 1 | `Silent Audio` | `AUDIO` | 音频 |

<a name="node-9"></a>

### MiniMax H3 Silent Audio Slice (Internal)

工作流标识 `MiniMaxH3SilentAudioSlice`　·　菜单 `MiniMax H3/Internal`

```mermaid
flowchart LR
    N["MiniMax H3 Silent Audio Slice (Internal)"]
    A["plan · MINIMAX_H3_TIMELINE_PLAN"] -->|必填| N
    N -->|输出| Z["Silent Audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| 输出 1 | `Silent Audio` | `AUDIO` | 音频 |

<a name="node-10"></a>

### MiniMax H3 Finite Segment Sampler

工作流标识 `MiniMaxH3FiniteSegmentSampler`　·　菜单 `MiniMax H3/Long Video`

```mermaid
flowchart LR
    N["MiniMax H3 Finite Segment Sampler"]
    A["model · MODEL<br/>clip · CLIP<br/>vae · VAE<br/>audio_vae · VAE<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["Last Sampled Latent · LATENT<br/>Merged Frames · IMAGE<br/>Merged Audio · AUDIO<br/>Sampling Status · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `continue_audio_latent` | `BOOLEAN` | 布尔值 |
| 必填 | `ref_image_size` | `COMBO` | 下拉选项 |
| 输出 1 | `Last Sampled Latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `Merged Frames` | `IMAGE` | 图像批次 |
| 输出 3 | `Merged Audio` | `AUDIO` | 音频 |
| 输出 4 | `Sampling Status` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
