# MiniMax H3 Director

简体中文 · [English](README.en.md)

## 简介

将 MiniMax H3 长片段生成拆成有限次循环，让后续片段沿用前段的潜变量。

**主要功能**

- 有限循环可返回分段总数和当前状态
- 续写时可指定重叠帧数并选择是否延续音频潜变量
- 按目标帧数一起裁剪视频和音轨

<a name="catalog"></a>

[查看全部 22 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>跟随主音轨分段生成视频</summary>

先根据主音轨规划片段长度和循环次数，再让每段沿用上一段的潜变量。合并后裁去超出目标时长的尾帧或音频，检查音画是否对齐。

相关节点　[MiniMax H3 Locked Audio Master (Internal)](docs-cn/ports-01.md#node-6) · [MiniMax H3 Initialize Segment Loop](docs-cn/ports-02.md#node-13) · [MiniMax H3 Finite Latent Continuation (Internal)](docs-cn/ports-01.md#node-2) · [MiniMax H3 Finite Output Trim (Internal)](docs-cn/ports-01.md#node-3)

![跟随主音轨分段生成视频](docs-cn/art/workflow.svg)

![MiniMax H3 Locked Audio Master (Internal) 接线图](docs-cn/art/node-006.svg)

</details>

<details>
<summary>按目标帧数裁剪音视频</summary>

将五帧画面和 `0.25` 秒单声道音频一起裁剪，目标帧数设为 `2`。

示例节点　[MiniMax H3 Finite Output Trim (Internal)](docs-cn/ports-01.md#node-3)

![按目标帧数裁剪音视频](docs-cn/art/node-003.svg)

</details>

## ComfyUI 工作流

[按目标帧数裁剪音视频 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/068-h3-finite-trim.json)

预览图尺寸应为 `64 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-minimaxh3-director-offline@0.8.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `MiniMax H3 Initialize Segment Loop`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
