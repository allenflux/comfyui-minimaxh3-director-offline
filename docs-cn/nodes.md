# MiniMax H3 Director · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<details>
<summary>跳转到菜单分组</summary>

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

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMax H3 Finite Segment Sampler](ports-01.md#node-10) | `MiniMaxH3FiniteSegmentSampler` | 10 / 0 | `LATENT` · `IMAGE` · `AUDIO` … |

<a name="group-3"></a>

### MiniMax H3/Long Video/Loop

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMax H3 Accumulate Loop Segment](ports-02.md#node-11) | `MiniMaxH3FiniteLoopAccumulate` | 7 / 0 | `MINIMAX_H3_FINITE_LOOP_STATE` · `IMAGE` · `AUDIO` |
| [MiniMax H3 Finish Segment Loop](ports-02.md#node-12) | `MiniMaxH3FiniteLoopOutput` | 1 / 0 | `LATENT` · `IMAGE` · `AUDIO` … |
| [MiniMax H3 Initialize Segment Loop](ports-02.md#node-13) | `MiniMaxH3FiniteLoopInitialize` | 1 / 0 | `MINIMAX_H3_FINITE_LOOP_STATE` · `INT` |
| [MiniMax H3 Prepare Loop Segment](ports-02.md#node-14) | `MiniMaxH3FiniteLoopPrepare` | 11 / 0 | `CONDITIONING` · `LATENT` · `MODEL` … |
| [MiniMax H3 Select Loop Segment](ports-02.md#node-15) | `MiniMaxH3FiniteLoopSegment` | 2 / 0 | `MINIMAX_H3_TIMELINE_PLAN` · `STRING` · `INT` … |

<a name="group-4"></a>

### MiniMax H3/Presets

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMax H3 Local Preset Loader](ports-02.md#node-16) | `MiniMaxH3PresetLoader` | 1 / 0 | `MINIMAX_H3_TIMELINE_PRESET` · `STRING` |
| [MiniMax H3 Preset Export](ports-02.md#node-17) | `MiniMaxH3PresetExporter` | 2 / 2 | `STRING` |

<a name="group-5"></a>

### MiniMax-H3

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMax H3 Omni Media Prompt Bridge](ports-02.md#node-18) | `MiniMaxH3OmniPromptBridge` | 8 / 3 | `STRING` |

<a name="group-6"></a>

### model/conditioning/minimax

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMax H3 Material Planner](ports-02.md#node-19) | `MiniMaxH3TimelinePlanner` | 4 / 2 | `MINIMAX_H3_TIMELINE_PLAN` · `MINIMAX_H3_OMNI_MEDIA_BUNDLE` · `MINIMAX_H3_FINITE_SEGMENT_PLAN` |
| [MiniMax H3 Plan Encoder](ports-02.md#node-20) | `MiniMaxH3TimelineEncoder` | 6 / 0 | `CONDITIONING` · `LATENT` · `AUDIO` |
| [MiniMax H3 Timeline Director](ports-03.md#node-21) | `MiniMaxH3TimelineDirector` | 9 / 0 | `CONDITIONING` · `LATENT` · `AUDIO` |

<a name="group-7"></a>

### selflift

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMax H3 Two-Stage Sampler](ports-03.md#node-22) | `MiniMaxH3TimelineSelfLiftSampler` | 15 / 2 | `LATENT` |
