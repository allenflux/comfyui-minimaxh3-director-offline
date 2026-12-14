# ComfyUI\_MiniMaxH3\_Director · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMax H3 Timeline Director](#node-21) | `MiniMaxH3TimelineDirector` | 9 / 0 | `CONDITIONING` · `LATENT` · `AUDIO` |
| [MiniMax H3 Two-Stage Sampler](#node-22) | `MiniMaxH3TimelineSelfLiftSampler` | 15 / 2 | `LATENT` |

<a name="node-21"></a>

### MiniMax H3 Timeline Director

工作流标识 `MiniMaxH3TimelineDirector`　·　菜单 `model/conditioning/minimax`

```mermaid
flowchart LR
    N["MiniMax H3 Timeline Director"]
    A["clip · CLIP<br/>vae · VAE<br/>audio_vae · VAE<br/>prompt · STRING<br/>另有 5 项"] -->|必填| N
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
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `width` | `INT` | 32 ～ 16384 |
| 必填 | `height` | `INT` | 32 ～ 16384 |
| 必填 | `generation_seconds` | `FLOAT` | 0.21 ～ 150.0 |
| 必填 | `ref_image_size` | `COMBO` | 下拉选项 |
| 必填 | `timeline_data` | `STRING` | 文本 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 3 | `Merged Video Audio` | `AUDIO` | 音频 |
| 输出 4 | `Merged Standalone Audio` | `AUDIO` | 音频 |

<a name="node-22"></a>

### MiniMax H3 Two-Stage Sampler

工作流标识 `MiniMaxH3TimelineSelfLiftSampler`　·　菜单 `selflift`

```mermaid
flowchart LR
    N["MiniMax H3 Two-Stage Sampler"]
    A["model · MODEL<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>vae · VAE<br/>另有 11 项"] -->|必填| N
    B["model_hires · MODEL<br/>highres_tiling · BOOLEAN"] -->|可选| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `transition_step` | `INT` | 1 ～ 10000 |
| 必填 | `lowres_scale` | `FLOAT` | 0.25 ～ 1.0 |
| 必填 | `rho` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `w_min` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `w_max` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `upscaler_model` | `COMBO` | 下拉选项 |
| 可选 | `model_hires` | `MODEL` | 扩散模型 |
| 可选 | `highres_tiling` | `BOOLEAN` | 布尔值 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)
