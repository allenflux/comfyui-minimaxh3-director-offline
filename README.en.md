# MiniMax H3 Director

[简体中文](README.md) · English

## About

Generate long MiniMax H3 sequences in a finite loop, carrying latents between segments and keeping the result aligned to a master audio track.

**Features**

- Track segment count and state across a finite loop
- Set frame overlap and optionally carry audio latents across segments
- Trim video and audio together to a target frame count

<a name="catalog"></a>

[Browse all 22 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Generate video segments against a master track</summary>

1. Prepare master audio and starting conditions.
2. Plan the segment loop count.
3. Continue from the previous latent.
4. Merge segments and trim excess frames.

Nodes · [MiniMax H3 Locked Audio Master (Internal)](docs-en/ports-01.md#node-6) · [MiniMax H3 Initialize Segment Loop](docs-en/ports-02.md#node-13) · [MiniMax H3 Finite Latent Continuation (Internal)](docs-en/ports-01.md#node-2) · [MiniMax H3 Finite Output Trim (Internal)](docs-en/ports-01.md#node-3)

![Generate video segments against a master track (Chinese diagram)](docs-cn/art/workflow.svg)

![MiniMax H3 Locked Audio Master (Internal) wiring diagram](docs-cn/art/node-006.svg)

</details>

<details>
<summary>Trim video and audio together</summary>

Trim five frames and `0.25` seconds of mono audio together with `output_frames` set to `2`.

Example node · [MiniMax H3 Finite Output Trim (Internal)](docs-en/ports-01.md#node-3)

![Trim video and audio together](docs-cn/art/node-003.svg)

</details>

## ComfyUI workflow

[Trim video and audio together · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/068-h3-finite-trim.json)

The preview should measure `64 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-minimaxh3-director-offline@0.8.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `MiniMax H3 Initialize Segment Loop`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
