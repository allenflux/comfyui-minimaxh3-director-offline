<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="MiniMax H3 Director · 沿用前段潜变量续写视频并对齐主音轨"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/068-h3-finite-trim.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

将 MiniMax H3 长片段生成拆成有限次循环，让后续片段沿用前段的潜变量。可锁定主音轨、累积各段结果并裁掉多余的尾帧或音频。

## 使用示例

![准备主音轨与起始条件 → 规划分段循环次数 → 沿用上段潜变量续写 → 合并片段并裁去尾帧](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **0.8.4**　·　**22** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-minimaxh3-director-offline@0.8.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **MiniMax H3 Finite Audio Tail Trim (Internal)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMax H3 Finite Audio Tail Trim (Internal)](docs-cn/ports-01.md#node-1) | `MiniMaxH3FiniteAudioTrimTail` | 2 / 0 | `AUDIO` |
| [MiniMax H3 Finite Latent Continuation (Internal)](docs-cn/ports-01.md#node-2) | `MiniMaxH3FiniteLatentContinuation` | 7 / 4 | `CONDITIONING` · `LATENT` · `INT` … |
| [MiniMax H3 Finite Output Trim (Internal)](docs-cn/ports-01.md#node-3) | `MiniMaxH3FiniteOutputTrim` | 3 / 0 | `IMAGE` · `AUDIO` |
| [MiniMax H3 Finite Segment Finalize (Internal)](docs-cn/ports-01.md#node-4) | `MiniMaxH3FiniteSegmentFinalize` | 5 / 2 | `LATENT` · `IMAGE` · `AUDIO` |
| [MiniMax H3 Lock Audio Latent (Internal)](docs-cn/ports-01.md#node-5) | `MiniMaxH3LockAudioLatent` | 2 / 0 | `LATENT` |
| [MiniMax H3 Locked Audio Master (Internal)](docs-cn/ports-01.md#node-6) | `MiniMaxH3LockedAudioMaster` | 1 / 0 | `AUDIO` |
| [MiniMax H3 Locked Audio Slice (Internal)](docs-cn/ports-01.md#node-7) | `MiniMaxH3LockedAudioSlice` | 1 / 0 | `AUDIO` |
| [MiniMax H3 Silent Audio Master (Internal)](docs-cn/ports-01.md#node-8) | `MiniMaxH3SilentAudioMaster` | 1 / 0 | `AUDIO` |
| [MiniMax H3 Silent Audio Slice (Internal)](docs-cn/ports-01.md#node-9) | `MiniMaxH3SilentAudioSlice` | 1 / 0 | `AUDIO` |
| [MiniMax H3 Finite Segment Sampler](docs-cn/ports-01.md#node-10) | `MiniMaxH3FiniteSegmentSampler` | 10 / 0 | `LATENT` · `IMAGE` · `AUDIO` … |
| [MiniMax H3 Accumulate Loop Segment](docs-cn/ports-02.md#node-11) | `MiniMaxH3FiniteLoopAccumulate` | 7 / 0 | `MINIMAX_H3_FINITE_LOOP_STATE` · `IMAGE` · `AUDIO` |
| [MiniMax H3 Finish Segment Loop](docs-cn/ports-02.md#node-12) | `MiniMaxH3FiniteLoopOutput` | 1 / 0 | `LATENT` · `IMAGE` · `AUDIO` … |
| [MiniMax H3 Initialize Segment Loop](docs-cn/ports-02.md#node-13) | `MiniMaxH3FiniteLoopInitialize` | 1 / 0 | `MINIMAX_H3_FINITE_LOOP_STATE` · `INT` |
| [MiniMax H3 Prepare Loop Segment](docs-cn/ports-02.md#node-14) | `MiniMaxH3FiniteLoopPrepare` | 11 / 0 | `CONDITIONING` · `LATENT` · `MODEL` … |
| [MiniMax H3 Select Loop Segment](docs-cn/ports-02.md#node-15) | `MiniMaxH3FiniteLoopSegment` | 2 / 0 | `MINIMAX_H3_TIMELINE_PLAN` · `STRING` · `INT` … |
| [MiniMax H3 Local Preset Loader](docs-cn/ports-02.md#node-16) | `MiniMaxH3PresetLoader` | 1 / 0 | `MINIMAX_H3_TIMELINE_PRESET` · `STRING` |
| [MiniMax H3 Preset Export](docs-cn/ports-02.md#node-17) | `MiniMaxH3PresetExporter` | 2 / 2 | `STRING` |
| [MiniMax H3 Omni Media Prompt Bridge](docs-cn/ports-02.md#node-18) | `MiniMaxH3OmniPromptBridge` | 8 / 3 | `STRING` |
| [MiniMax H3 Material Planner](docs-cn/ports-02.md#node-19) | `MiniMaxH3TimelinePlanner` | 4 / 2 | `MINIMAX_H3_TIMELINE_PLAN` · `MINIMAX_H3_OMNI_MEDIA_BUNDLE` · `MINIMAX_H3_FINITE_SEGMENT_PLAN` |
| [MiniMax H3 Plan Encoder](docs-cn/ports-02.md#node-20) | `MiniMaxH3TimelineEncoder` | 6 / 0 | `CONDITIONING` · `LATENT` · `AUDIO` |
| [MiniMax H3 Timeline Director](docs-cn/ports-03.md#node-21) | `MiniMaxH3TimelineDirector` | 9 / 0 | `CONDITIONING` · `LATENT` · `AUDIO` |
| [MiniMax H3 Two-Stage Sampler](docs-cn/ports-03.md#node-22) | `MiniMaxH3TimelineSelfLiftSampler` | 15 / 2 | `LATENT` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-minimaxh3-director-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_MiniMaxH3_Director](https://github.com/Songssx/ComfyUI-MiniMaxH3-TimelineDirector.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`4` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
