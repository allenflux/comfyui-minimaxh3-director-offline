# ComfyUI\_MiniMaxH3\_Director · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMax H3 Accumulate Loop Segment](#node-11) | `MiniMaxH3FiniteLoopAccumulate` | 7 / 0 | `MINIMAX_H3_FINITE_LOOP_STATE` · `IMAGE` · `AUDIO` |
| [MiniMax H3 Finish Segment Loop](#node-12) | `MiniMaxH3FiniteLoopOutput` | 1 / 0 | `LATENT` · `IMAGE` · `AUDIO` … |
| [MiniMax H3 Initialize Segment Loop](#node-13) | `MiniMaxH3FiniteLoopInitialize` | 1 / 0 | `MINIMAX_H3_FINITE_LOOP_STATE` · `INT` |
| [MiniMax H3 Prepare Loop Segment](#node-14) | `MiniMaxH3FiniteLoopPrepare` | 11 / 0 | `CONDITIONING` · `LATENT` · `MODEL` … |
| [MiniMax H3 Select Loop Segment](#node-15) | `MiniMaxH3FiniteLoopSegment` | 2 / 0 | `MINIMAX_H3_TIMELINE_PLAN` · `STRING` · `INT` … |
| [MiniMax H3 Local Preset Loader](#node-16) | `MiniMaxH3PresetLoader` | 1 / 0 | `MINIMAX_H3_TIMELINE_PRESET` · `STRING` |
| [MiniMax H3 Preset Export](#node-17) | `MiniMaxH3PresetExporter` | 2 / 2 | `STRING` |
| [MiniMax H3 Omni Media Prompt Bridge](#node-18) | `MiniMaxH3OmniPromptBridge` | 8 / 3 | `STRING` |
| [MiniMax H3 Material Planner](#node-19) | `MiniMaxH3TimelinePlanner` | 4 / 2 | `MINIMAX_H3_TIMELINE_PLAN` · `MINIMAX_H3_OMNI_MEDIA_BUNDLE` · `MINIMAX_H3_FINITE_SEGMENT_PLAN` |
| [MiniMax H3 Plan Encoder](#node-20) | `MiniMaxH3TimelineEncoder` | 6 / 0 | `CONDITIONING` · `LATENT` · `AUDIO` |

<a name="node-11"></a>

### MiniMax H3 Accumulate Loop Segment

工作流标识 `MiniMaxH3FiniteLoopAccumulate`　·　菜单 `MiniMax H3/Long Video/Loop`

```mermaid
flowchart LR
    N["MiniMax H3 Accumulate Loop Segment"]
    A["finite_plan · MINIMAX_H3_FINITE_SEGMENT_PLAN<br/>loop_state · MINIMAX_H3_FINITE_LOOP_STATE<br/>sampled_latent · LATENT<br/>images · IMAGE<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["Next Loop State · MINIMAX_H3_FINITE_LOOP_STATE<br/>Merged Frames · IMAGE<br/>Merged Audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| 必填 | `loop_state` | `MINIMAX_H3_FINITE_LOOP_STATE` | — |
| 必填 | `sampled_latent` | `LATENT` | 潜空间样本 |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `audio` | `AUDIO` | 音频 |
| 必填 | `iteration_index` | `INT` | 接线输入 |
| 必填 | `continue_audio_latent` | `BOOLEAN` | 布尔值 |
| 输出 1 | `Next Loop State` | `MINIMAX_H3_FINITE_LOOP_STATE` | — |
| 输出 2 | `Merged Frames` | `IMAGE` | 图像批次 |
| 输出 3 | `Merged Audio` | `AUDIO` | 音频 |

<a name="node-12"></a>

### MiniMax H3 Finish Segment Loop

工作流标识 `MiniMaxH3FiniteLoopOutput`　·　菜单 `MiniMax H3/Long Video/Loop`

```mermaid
flowchart LR
    N["MiniMax H3 Finish Segment Loop"]
    A["loop_state · MINIMAX_H3_FINITE_LOOP_STATE"] -->|必填| N
    N -->|输出| Z["Last Sampled Latent · LATENT<br/>Merged Frames · IMAGE<br/>Merged Audio · AUDIO<br/>Loop Status · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `loop_state` | `MINIMAX_H3_FINITE_LOOP_STATE` | — |
| 输出 1 | `Last Sampled Latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `Merged Frames` | `IMAGE` | 图像批次 |
| 输出 3 | `Merged Audio` | `AUDIO` | 音频 |
| 输出 4 | `Loop Status` | `STRING` | 文本 |

<a name="node-13"></a>

### MiniMax H3 Initialize Segment Loop

工作流标识 `MiniMaxH3FiniteLoopInitialize`　·　菜单 `MiniMax H3/Long Video/Loop`

```mermaid
flowchart LR
    N["MiniMax H3 Initialize Segment Loop"]
    A["finite_plan · MINIMAX_H3_FINITE_SEGMENT_PLAN"] -->|必填| N
    N -->|输出| Z["Initial Loop State · MINIMAX_H3_FINITE_LOOP_STATE<br/>Segment Count · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| 输出 1 | `Initial Loop State` | `MINIMAX_H3_FINITE_LOOP_STATE` | — |
| 输出 2 | `Segment Count` | `INT` | 整数 |

<a name="node-14"></a>

### MiniMax H3 Prepare Loop Segment

工作流标识 `MiniMaxH3FiniteLoopPrepare`　·　菜单 `MiniMax H3/Long Video/Loop`

```mermaid
flowchart LR
    N["MiniMax H3 Prepare Loop Segment"]
    A["finite_plan · MINIMAX_H3_FINITE_SEGMENT_PLAN<br/>loop_state · MINIMAX_H3_FINITE_LOOP_STATE<br/>segment_plan · MINIMAX_H3_TIMELINE_PLAN<br/>positive · CONDITIONING<br/>另有 7 项"] -->|必填| N
    N -->|输出| Z["Positive · CONDITIONING<br/>Sampling Latent · LATENT<br/>Sampling Model · MODEL<br/>Actual Overlap Frames · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| 必填 | `loop_state` | `MINIMAX_H3_FINITE_LOOP_STATE` | — |
| 必填 | `segment_plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `target_latent` | `LATENT` | 潜空间样本 |
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `iteration_index` | `INT` | 接线输入 |
| 必填 | `continue_audio_latent` | `BOOLEAN` | 布尔值 |
| 输出 1 | `Positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `Sampling Latent` | `LATENT` | 潜空间样本 |
| 输出 3 | `Sampling Model` | `MODEL` | 扩散模型 |
| 输出 4 | `Actual Overlap Frames` | `INT` | 整数 |

<a name="node-15"></a>

### MiniMax H3 Select Loop Segment

工作流标识 `MiniMaxH3FiniteLoopSegment`　·　菜单 `MiniMax H3/Long Video/Loop`

```mermaid
flowchart LR
    N["MiniMax H3 Select Loop Segment"]
    A["finite_plan · MINIMAX_H3_FINITE_SEGMENT_PLAN<br/>iteration_index · INT"] -->|必填| N
    N -->|输出| Z["Segment Material Plan · MINIMAX_H3_TIMELINE_PLAN<br/>Segment Prompt · STRING<br/>Overlap Frames · INT<br/>Use Two-Stage Sampling · BOOLEAN<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| 必填 | `iteration_index` | `INT` | 接线输入 |
| 输出 1 | `Segment Material Plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| 输出 2 | `Segment Prompt` | `STRING` | 文本 |
| 输出 3 | `Overlap Frames` | `INT` | 整数 |
| 输出 4 | `Use Two-Stage Sampling` | `BOOLEAN` | 布尔值 |
| 输出 5 | `Two-Stage Model` | `STRING` | 文本 |
| 输出 6 | `High-Resolution Steps` | `INT` | 整数 |

<a name="node-16"></a>

### MiniMax H3 Local Preset Loader

工作流标识 `MiniMaxH3PresetLoader`　·　菜单 `MiniMax H3/Presets`

```mermaid
flowchart LR
    N["MiniMax H3 Local Preset Loader"]
    A["preset_name · COMBO"] -->|必填| N
    N -->|输出| Z["Preset Data · MINIMAX_H3_TIMELINE_PRESET<br/>Preset Name · STRING<br/>Preset Status · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `preset_name` | `COMBO` | 下拉选项 |
| 输出 1 | `Preset Data` | `MINIMAX_H3_TIMELINE_PRESET` | — |
| 输出 2 | `Preset Name` | `STRING` | 文本 |
| 输出 3 | `Preset Status` | `STRING` | 文本 |

<a name="node-17"></a>

### MiniMax H3 Preset Export

工作流标识 `MiniMaxH3PresetExporter`　·　菜单 `MiniMax H3/Presets`

```mermaid
flowchart LR
    N["MiniMax H3 Preset Export"]
    A["preset_name · STRING<br/>save_mode · COMBO"] -->|必填| N
    B["material_plan · MINIMAX_H3_TIMELINE_PLAN<br/>segment_plan · MINIMAX_H3_FINITE_SEGMENT_PLAN"] -->|可选| N
    N -->|输出| Z["Saved Folder · STRING<br/>Save Status · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `preset_name` | `STRING` | 文本 |
| 必填 | `save_mode` | `COMBO` | 下拉选项 |
| 可选 | `material_plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| 可选 | `segment_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| 输出 1 | `Saved Folder` | `STRING` | 文本 |
| 输出 2 | `Save Status` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-18"></a>

### MiniMax H3 Omni Media Prompt Bridge

工作流标识 `MiniMaxH3OmniPromptBridge`　·　菜单 `MiniMax-H3`

```mermaid
flowchart LR
    N["MiniMax H3 Omni Media Prompt Bridge"]
    A["media_bundle · MINIMAX_H3_OMNI_MEDIA_BUNDLE<br/>task · COMBO<br/>prompt · STRING<br/>model · COMBO<br/>另有 4 项"] -->|必填| N
    B["options · H3_REWRITER_OPTIONS<br/>max_frames · INT<br/>bypass · BOOLEAN"] -->|可选| N
    N -->|输出| Z["rewritten_prompt · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `media_bundle` | `MINIMAX_H3_OMNI_MEDIA_BUNDLE` | — |
| 必填 | `task` | `COMBO` | 下拉选项 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `quantization` | `COMBO` | 下拉选项 |
| 必填 | `greedy` | `BOOLEAN` | 布尔值 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 可选 | `options` | `H3_REWRITER_OPTIONS` | — |
| 可选 | `max_frames` | `INT` | 1 ～ 64 |
| 可选 | `bypass` | `BOOLEAN` | 布尔值 |
| 输出 1 | `rewritten_prompt` | `STRING` | 文本 |

<a name="node-19"></a>

### MiniMax H3 Material Planner

工作流标识 `MiniMaxH3TimelinePlanner`　·　菜单 `model/conditioning/minimax`

```mermaid
flowchart LR
    N["MiniMax H3 Material Planner"]
    A["width · INT<br/>height · INT<br/>generation_seconds · FLOAT<br/>timeline_data · STRING"] -->|必填| N
    B["import_preset · MINIMAX_H3_TIMELINE_PRESET<br/>prompt_index · INT"] -->|可选| N
    N -->|输出| Z["Material Plan · MINIMAX_H3_TIMELINE_PLAN<br/>Omni Media Bundle · MINIMAX_H3_OMNI_MEDIA_BUNDLE<br/>Segment Plan · MINIMAX_H3_FINITE_SEGMENT_PLAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 32 ～ 16384 |
| 必填 | `height` | `INT` | 32 ～ 16384 |
| 必填 | `generation_seconds` | `FLOAT` | 0.21 ～ 150.0 |
| 必填 | `timeline_data` | `STRING` | 文本 |
| 可选 | `import_preset` | `MINIMAX_H3_TIMELINE_PRESET` | — |
| 可选 | `prompt_index` | `INT` | 接线输入 |
| 输出 1 | `Material Plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| 输出 2 | `Omni Media Bundle` | `MINIMAX_H3_OMNI_MEDIA_BUNDLE` | — |
| 输出 3 | `Segment Plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |

<a name="node-20"></a>

### MiniMax H3 Plan Encoder

工作流标识 `MiniMaxH3TimelineEncoder`　·　菜单 `model/conditioning/minimax`

```mermaid
flowchart LR
    N["MiniMax H3 Plan Encoder"]
    A["clip · CLIP<br/>vae · VAE<br/>audio_vae · VAE<br/>plan · MINIMAX_H3_TIMELINE_PLAN<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["positive · CONDITIONING<br/>LATENT<br/>Merged Video Audio · AUDIO<br/>Merged Standalone Audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `ref_image_size` | `COMBO` | 下拉选项 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 3 | `Merged Video Audio` | `AUDIO` | 音频 |
| 输出 4 | `Merged Standalone Audio` | `AUDIO` | 音频 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
