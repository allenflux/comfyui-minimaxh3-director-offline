# MiniMax H3 Director · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `MiniMaxH3FiniteAudioTrimTail` · Menu `MiniMax H3/Internal`

![MiniMax H3 Finite Audio Tail Trim (Internal) · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `audio` | `AUDIO` | Audio |
| Required | `overlap_frames` | `INT` | 1 to 3592 |
| Output 1 | `Trimmed Audio` | `AUDIO` | Audio |

<a name="node-2"></a>

### MiniMax H3 Finite Latent Continuation (Internal)

Workflow ID `MiniMaxH3FiniteLatentContinuation` · Menu `MiniMax H3/Internal`

![MiniMax H3 Finite Latent Continuation (Internal) · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `target_latent` | `LATENT` | Latent samples |
| Required | `iteration` | `INT` | Connected input |
| Required | `overlap_frames` | `INT` | 0 to 3592 |
| Required | `continue_audio_latent` | `BOOLEAN` | Boolean |
| Required | `model` | `MODEL` | Diffusion model |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Optional | `previous_latent` | `LATENT` | Latent samples |
| Optional | `previous_images` | `IMAGE` | Image batch |
| Optional | `vae` | `VAE` | VAE |
| Optional | `audio_vae` | `VAE` | VAE |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `Target Latent` | `LATENT` | Latent samples |
| Output 3 | `Actual Overlap Frames` | `INT` | Integer |
| Output 4 | `Sampling Model` | `MODEL` | Diffusion model |

<a name="node-3"></a>

### MiniMax H3 Finite Output Trim (Internal)

Workflow ID `MiniMaxH3FiniteOutputTrim` · Menu `MiniMax H3/Internal`

![MiniMax H3 Finite Output Trim (Internal) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `audio` | `AUDIO` | Audio |
| Required | `output_frames` | `INT` | Connected input |
| Output 1 | `Trimmed Frames` | `IMAGE` | Image batch |
| Output 2 | `Trimmed Audio` | `AUDIO` | Audio |

<a name="node-4"></a>

### MiniMax H3 Finite Segment Finalize (Internal)

Workflow ID `MiniMaxH3FiniteSegmentFinalize` · Menu `MiniMax H3/Internal`

![MiniMax H3 Finite Segment Finalize (Internal) · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sampled_latent` | `LATENT` | Latent samples |
| Required | `images` | `IMAGE` | Image batch |
| Required | `iteration` | `INT` | Connected input |
| Required | `overlap_frames` | `INT` | 0 to 3592 |
| Required | `trim_audio_head` | `BOOLEAN` | Boolean |
| Optional | `audio` | `AUDIO` | Audio |
| Optional | `accumulated_images` | `IMAGE` | Image batch |
| Output 1 | `Complete Latent` | `LATENT` | Latent samples |
| Output 2 | `Deduplicated Frames` | `IMAGE` | Image batch |
| Output 3 | `Deduplicated Audio` | `AUDIO` | Audio |

<a name="node-5"></a>

### MiniMax H3 Lock Audio Latent (Internal)

Workflow ID `MiniMaxH3LockAudioLatent` · Menu `MiniMax H3/Internal`

![MiniMax H3 Lock Audio Latent (Internal) · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `target_latent` | `LATENT` | Latent samples |
| Required | `audio_latent` | `LATENT` | Latent samples |
| Output 1 | `Locked AV Latent` | `LATENT` | Latent samples |

<a name="node-6"></a>

### MiniMax H3 Locked Audio Master (Internal)

Workflow ID `MiniMaxH3LockedAudioMaster` · Menu `MiniMax H3/Internal`

![MiniMax H3 Locked Audio Master (Internal) · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| Output 1 | `Original Audio` | `AUDIO` | Audio |

<a name="node-7"></a>

### MiniMax H3 Locked Audio Slice (Internal)

Workflow ID `MiniMaxH3LockedAudioSlice` · Menu `MiniMax H3/Internal`

![MiniMax H3 Locked Audio Slice (Internal) · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| Output 1 | `Locked Audio` | `AUDIO` | Audio |

<a name="node-8"></a>

### MiniMax H3 Silent Audio Master (Internal)

Workflow ID `MiniMaxH3SilentAudioMaster` · Menu `MiniMax H3/Internal`

![MiniMax H3 Silent Audio Master (Internal) · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| Output 1 | `Silent Audio` | `AUDIO` | Audio |

<a name="node-9"></a>

### MiniMax H3 Silent Audio Slice (Internal)

Workflow ID `MiniMaxH3SilentAudioSlice` · Menu `MiniMax H3/Internal`

![MiniMax H3 Silent Audio Slice (Internal) · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| Output 1 | `Silent Audio` | `AUDIO` | Audio |

<a name="node-10"></a>

### MiniMax H3 Finite Segment Sampler

Workflow ID `MiniMaxH3FiniteSegmentSampler` · Menu `MiniMax H3/Long Video`

![MiniMax H3 Finite Segment Sampler · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `seed` | `INT` | Integer |
| Required | `continue_audio_latent` | `BOOLEAN` | Boolean |
| Required | `ref_image_size` | `COMBO` | Dropdown |
| Output 1 | `Last Sampled Latent` | `LATENT` | Latent samples |
| Output 2 | `Merged Frames` | `IMAGE` | Image batch |
| Output 3 | `Merged Audio` | `AUDIO` | Audio |
| Output 4 | `Sampling Status` | `STRING` | Text |

[Node index](nodes.md) · [Next](ports-02.md)
