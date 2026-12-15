# MiniMax H3 Director · Node reference

[Node index](nodes.md) · [Previous](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MiniMax H3 Timeline Director](#node-21) | `MiniMaxH3TimelineDirector` | 9 / 0 | `CONDITIONING` · `LATENT` · `AUDIO` |
| [MiniMax H3 Two-Stage Sampler](#node-22) | `MiniMaxH3TimelineSelfLiftSampler` | 15 / 2 | `LATENT` |

<a name="node-21"></a>

### MiniMax H3 Timeline Director

Workflow ID `MiniMaxH3TimelineDirector` · Menu `model/conditioning/minimax`

![MiniMax H3 Timeline Director · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `prompt` | `STRING` | Text |
| Required | `width` | `INT` | 32 to 16384 |
| Required | `height` | `INT` | 32 to 16384 |
| Required | `generation_seconds` | `FLOAT` | 0.21 to 150.0 |
| Required | `ref_image_size` | `COMBO` | Dropdown |
| Required | `timeline_data` | `STRING` | Text |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `LATENT` | `LATENT` | Latent samples |
| Output 3 | `Merged Video Audio` | `AUDIO` | Audio |
| Output 4 | `Merged Standalone Audio` | `AUDIO` | Audio |

<a name="node-22"></a>

### MiniMax H3 Two-Stage Sampler

Workflow ID `MiniMaxH3TimelineSelfLiftSampler` · Menu `selflift`

![MiniMax H3 Two-Stage Sampler · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `seed` | `INT` | Integer |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `transition_step` | `INT` | 1 to 10000 |
| Required | `lowres_scale` | `FLOAT` | 0.25 to 1.0 |
| Required | `rho` | `FLOAT` | 0.0 to 1.0 |
| Required | `w_min` | `FLOAT` | 0.0 to 1.0 |
| Required | `w_max` | `FLOAT` | 0.0 to 1.0 |
| Required | `upscaler_model` | `COMBO` | Dropdown |
| Optional | `model_hires` | `MODEL` | Diffusion model |
| Optional | `highres_tiling` | `BOOLEAN` | Boolean |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

[Node index](nodes.md) · [Previous](ports-02.md)
