# MiniMax H3 Director · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `MiniMaxH3FiniteLoopAccumulate` · Menu `MiniMax H3/Long Video/Loop`

![MiniMax H3 Accumulate Loop Segment · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| Required | `loop_state` | `MINIMAX_H3_FINITE_LOOP_STATE` | — |
| Required | `sampled_latent` | `LATENT` | Latent samples |
| Required | `images` | `IMAGE` | Image batch |
| Required | `audio` | `AUDIO` | Audio |
| Required | `iteration_index` | `INT` | Connected input |
| Required | `continue_audio_latent` | `BOOLEAN` | Boolean |
| Output 1 | `Next Loop State` | `MINIMAX_H3_FINITE_LOOP_STATE` | — |
| Output 2 | `Merged Frames` | `IMAGE` | Image batch |
| Output 3 | `Merged Audio` | `AUDIO` | Audio |

<a name="node-12"></a>

### MiniMax H3 Finish Segment Loop

Workflow ID `MiniMaxH3FiniteLoopOutput` · Menu `MiniMax H3/Long Video/Loop`

![MiniMax H3 Finish Segment Loop · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `loop_state` | `MINIMAX_H3_FINITE_LOOP_STATE` | — |
| Output 1 | `Last Sampled Latent` | `LATENT` | Latent samples |
| Output 2 | `Merged Frames` | `IMAGE` | Image batch |
| Output 3 | `Merged Audio` | `AUDIO` | Audio |
| Output 4 | `Loop Status` | `STRING` | Text |

<a name="node-13"></a>

### MiniMax H3 Initialize Segment Loop

Workflow ID `MiniMaxH3FiniteLoopInitialize` · Menu `MiniMax H3/Long Video/Loop`

![MiniMax H3 Initialize Segment Loop · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| Output 1 | `Initial Loop State` | `MINIMAX_H3_FINITE_LOOP_STATE` | — |
| Output 2 | `Segment Count` | `INT` | Integer |

<a name="node-14"></a>

### MiniMax H3 Prepare Loop Segment

Workflow ID `MiniMaxH3FiniteLoopPrepare` · Menu `MiniMax H3/Long Video/Loop`

![MiniMax H3 Prepare Loop Segment · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| Required | `loop_state` | `MINIMAX_H3_FINITE_LOOP_STATE` | — |
| Required | `segment_plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `target_latent` | `LATENT` | Latent samples |
| Required | `model` | `MODEL` | Diffusion model |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `iteration_index` | `INT` | Connected input |
| Required | `continue_audio_latent` | `BOOLEAN` | Boolean |
| Output 1 | `Positive` | `CONDITIONING` | Conditioning |
| Output 2 | `Sampling Latent` | `LATENT` | Latent samples |
| Output 3 | `Sampling Model` | `MODEL` | Diffusion model |
| Output 4 | `Actual Overlap Frames` | `INT` | Integer |

<a name="node-15"></a>

### MiniMax H3 Select Loop Segment

Workflow ID `MiniMaxH3FiniteLoopSegment` · Menu `MiniMax H3/Long Video/Loop`

![MiniMax H3 Select Loop Segment · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `finite_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| Required | `iteration_index` | `INT` | Connected input |
| Output 1 | `Segment Material Plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| Output 2 | `Segment Prompt` | `STRING` | Text |
| Output 3 | `Overlap Frames` | `INT` | Integer |
| Output 4 | `Use Two-Stage Sampling` | `BOOLEAN` | Boolean |
| Output 5 | `Two-Stage Model` | `STRING` | Text |
| Output 6 | `High-Resolution Steps` | `INT` | Integer |

<a name="node-16"></a>

### MiniMax H3 Local Preset Loader

Workflow ID `MiniMaxH3PresetLoader` · Menu `MiniMax H3/Presets`

![MiniMax H3 Local Preset Loader · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `preset_name` | `COMBO` | Dropdown |
| Output 1 | `Preset Data` | `MINIMAX_H3_TIMELINE_PRESET` | — |
| Output 2 | `Preset Name` | `STRING` | Text |
| Output 3 | `Preset Status` | `STRING` | Text |

<a name="node-17"></a>

### MiniMax H3 Preset Export

Workflow ID `MiniMaxH3PresetExporter` · Menu `MiniMax H3/Presets`

![MiniMax H3 Preset Export · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `preset_name` | `STRING` | Text |
| Required | `save_mode` | `COMBO` | Dropdown |
| Optional | `material_plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| Optional | `segment_plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |
| Output 1 | `Saved Folder` | `STRING` | Text |
| Output 2 | `Save Status` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-18"></a>

### MiniMax H3 Omni Media Prompt Bridge

Workflow ID `MiniMaxH3OmniPromptBridge` · Menu `MiniMax-H3`

![MiniMax H3 Omni Media Prompt Bridge · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `media_bundle` | `MINIMAX_H3_OMNI_MEDIA_BUNDLE` | — |
| Required | `task` | `COMBO` | Dropdown |
| Required | `prompt` | `STRING` | Text |
| Required | `model` | `COMBO` | Dropdown |
| Required | `quantization` | `COMBO` | Dropdown |
| Required | `greedy` | `BOOLEAN` | Boolean |
| Required | `seed` | `INT` | Integer |
| Required | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Optional | `options` | `H3_REWRITER_OPTIONS` | — |
| Optional | `max_frames` | `INT` | 1 to 64 |
| Optional | `bypass` | `BOOLEAN` | Boolean |
| Output 1 | `rewritten_prompt` | `STRING` | Text |

<a name="node-19"></a>

### MiniMax H3 Material Planner

Workflow ID `MiniMaxH3TimelinePlanner` · Menu `model/conditioning/minimax`

![MiniMax H3 Material Planner · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 32 to 16384 |
| Required | `height` | `INT` | 32 to 16384 |
| Required | `generation_seconds` | `FLOAT` | 0.21 to 150.0 |
| Required | `timeline_data` | `STRING` | Text |
| Optional | `import_preset` | `MINIMAX_H3_TIMELINE_PRESET` | — |
| Optional | `prompt_index` | `INT` | Connected input |
| Output 1 | `Material Plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| Output 2 | `Omni Media Bundle` | `MINIMAX_H3_OMNI_MEDIA_BUNDLE` | — |
| Output 3 | `Segment Plan` | `MINIMAX_H3_FINITE_SEGMENT_PLAN` | — |

<a name="node-20"></a>

### MiniMax H3 Plan Encoder

Workflow ID `MiniMaxH3TimelineEncoder` · Menu `model/conditioning/minimax`

![MiniMax H3 Plan Encoder · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `plan` | `MINIMAX_H3_TIMELINE_PLAN` | — |
| Required | `prompt` | `STRING` | Text |
| Required | `ref_image_size` | `COMBO` | Dropdown |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `LATENT` | `LATENT` | Latent samples |
| Output 3 | `Merged Video Audio` | `AUDIO` | Audio |
| Output 4 | `Merged Standalone Audio` | `AUDIO` | Audio |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
