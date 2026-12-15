# MiniMax H3 Director · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [MiniMax H3/Internal](#group-1) (9)
- [MiniMax H3/Long Video](#group-2) (1)
- [MiniMax H3/Long Video/Loop](#group-3) (5)
- [MiniMax H3/Presets](#group-4) (2)
- [MiniMax-H3](#group-5) (1)
- [model/conditioning/minimax](#group-6) (3)
- [selflift](#group-7) (1)

</details>

<a name="group-1"></a>

### MiniMax H3/Internal

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MiniMax H3 Finite Audio Tail Trim (Internal)](ports-01.md#node-1) | `MiniMaxH3FiniteAudioTrimTail` | 2 / 0 | `AUDIO` |
| [MiniMax H3 Finite Latent Continuation (Internal)](ports-01.md#node-2) | `MiniMaxH3FiniteLatentContinuation` | 7 / 4 | `CONDITIONING` · `LATENT` · `INT` … |
| [MiniMax H3 Finite Output Trim (Internal)](ports-01.md#node-3) | `MiniMaxH3FiniteOutputTrim` | 3 / 0 | `IMAGE` · `AUDIO` |
| [MiniMax H3 Finite Segment Finalize (Internal)](ports-01.md#node-4) | `MiniMaxH3FiniteSegmentFinalize` | 5 / 2 | `LATENT` · `IMAGE` · `AUDIO` |
| [MiniMax H3 Lock Audio Latent (Internal)](ports-01.md#node-5) | `MiniMaxH3LockAudioLatent` | 2 / 0 | `LATENT` |
| [MiniMax H3 Locked Audio Master (Internal)](ports-01.md#node-6) | `MiniMaxH3LockedAudioMaster` | 1 / 0 | `AUDIO` |
| [MiniMax H3 Locked Audio Slice (Internal)](ports-01.md#node-7) | `MiniMaxH3LockedAudioSlice` | 1 / 0 | `AUDIO` |
| [MiniMax H3 Silent Audio Master (Internal)](ports-01.md#node-8) | `MiniMaxH3SilentAudioMaster` | 1 / 0 | `AUDIO` |
| [MiniMax H3 Silent Audio Slice (Internal)](ports-01.md#node-9) | `MiniMaxH3SilentAudioSlice` | 1 / 0 | `AUDIO` |

<a name="group-2"></a>

### MiniMax H3/Long Video

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MiniMax H3 Finite Segment Sampler](ports-01.md#node-10) | `MiniMaxH3FiniteSegmentSampler` | 10 / 0 | `LATENT` · `IMAGE` · `AUDIO` … |

<a name="group-3"></a>

### MiniMax H3/Long Video/Loop

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MiniMax H3 Accumulate Loop Segment](ports-02.md#node-11) | `MiniMaxH3FiniteLoopAccumulate` | 7 / 0 | `MINIMAX_H3_FINITE_LOOP_STATE` · `IMAGE` · `AUDIO` |
| [MiniMax H3 Finish Segment Loop](ports-02.md#node-12) | `MiniMaxH3FiniteLoopOutput` | 1 / 0 | `LATENT` · `IMAGE` · `AUDIO` … |
| [MiniMax H3 Initialize Segment Loop](ports-02.md#node-13) | `MiniMaxH3FiniteLoopInitialize` | 1 / 0 | `MINIMAX_H3_FINITE_LOOP_STATE` · `INT` |
| [MiniMax H3 Prepare Loop Segment](ports-02.md#node-14) | `MiniMaxH3FiniteLoopPrepare` | 11 / 0 | `CONDITIONING` · `LATENT` · `MODEL` … |
| [MiniMax H3 Select Loop Segment](ports-02.md#node-15) | `MiniMaxH3FiniteLoopSegment` | 2 / 0 | `MINIMAX_H3_TIMELINE_PLAN` · `STRING` · `INT` … |

<a name="group-4"></a>

### MiniMax H3/Presets

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MiniMax H3 Local Preset Loader](ports-02.md#node-16) | `MiniMaxH3PresetLoader` | 1 / 0 | `MINIMAX_H3_TIMELINE_PRESET` · `STRING` |
| [MiniMax H3 Preset Export](ports-02.md#node-17) | `MiniMaxH3PresetExporter` | 2 / 2 | `STRING` |

<a name="group-5"></a>

### MiniMax-H3

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MiniMax H3 Omni Media Prompt Bridge](ports-02.md#node-18) | `MiniMaxH3OmniPromptBridge` | 8 / 3 | `STRING` |

<a name="group-6"></a>

### model/conditioning/minimax

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MiniMax H3 Material Planner](ports-02.md#node-19) | `MiniMaxH3TimelinePlanner` | 4 / 2 | `MINIMAX_H3_TIMELINE_PLAN` · `MINIMAX_H3_OMNI_MEDIA_BUNDLE` · `MINIMAX_H3_FINITE_SEGMENT_PLAN` |
| [MiniMax H3 Plan Encoder](ports-02.md#node-20) | `MiniMaxH3TimelineEncoder` | 6 / 0 | `CONDITIONING` · `LATENT` · `AUDIO` |
| [MiniMax H3 Timeline Director](ports-03.md#node-21) | `MiniMaxH3TimelineDirector` | 9 / 0 | `CONDITIONING` · `LATENT` · `AUDIO` |

<a name="group-7"></a>

### selflift

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MiniMax H3 Two-Stage Sampler](ports-03.md#node-22) | `MiniMaxH3TimelineSelfLiftSampler` | 15 / 2 | `LATENT` |
