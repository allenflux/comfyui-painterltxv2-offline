# PainterLTXV2

[简体中文](README.md) · English

## About

Build audio and video latents for LTX generation with optional start and end frames. Decode each stream separately after sampling.

**Features**

- Condition generation on both boundary frames
- Access joint latents or separate audio and video latents
- Choose a sampling interval and supply custom sigmas

<a name="catalog"></a>

[Browse all 3 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Generate a clip between two keyframes</summary>

1. Choose opening and closing frames.
2. Set frame count for the duration.
3. Build audio and video latents.
4. Sample and decode each stream separately.

Nodes · [Painter LTX2V](#node-1) · [PainterSamplerLTXV](#node-3)

![Generate a clip between two keyframes (Chinese diagram)](docs-cn/art/workflow.svg)

![Painter LTX2V wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Initialize video latents</summary>

The `pixel_space` VAE initializes latents for a `64 × 64` video with `9` frames at `24 fps`.

Example node · [Painter LTX2V](#node-1)

![Initialize video latents](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

[Initialize video latents · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/152-ltx-video-latent.json)

The preview should contain `'noise_mask': tensor`.

[Generate and upscale a video with audio in two stages · JSON](LTXV-workflow.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-painterltxv2-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Painter LTX2V`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Painter LTX2V</summary>

Workflow ID `PainterLTX2V` · Menu `latent/video/ltxv`

![Painter LTX2V · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `video_vae` | `VAE` | VAE |
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `length` | `INT` | 1 to 1024 |
| Required | `frame_rate` | `FLOAT` | 1.0 to 120.0 |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Optional | `audio_vae` | `VAE` | VAE |
| Optional | `start_image` | `IMAGE` | Image batch |
| Optional | `end_image` | `IMAGE` | Image batch |
| Output 1 | `latent` | `LATENT` | Latent samples |
| Output 2 | `video_latent` | `LATENT` | Latent samples |
| Output 3 | `audio_latent` | `LATENT` | Latent samples |

</details>

<a name="node-2"></a>

<details>
<summary>Painter LTX2V Plus</summary>

Workflow ID `PainterLTX2VPlus` · Menu `latent/video/ltxv`

![Painter LTX2V Plus · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `video_vae` | `VAE` | VAE |
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `length` | `INT` | 1 to 1024 |
| Required | `frame_rate` | `FLOAT` | 1.0 to 120.0 |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Optional | `audio_vae` | `VAE` | VAE |
| Optional | `start_image` | `IMAGE` | Image batch |
| Optional | `end_image` | `IMAGE` | Image batch |
| Optional | `latent` | `LATENT` | Latent samples |
| Optional | `upscale_model` | `LATENT_UPSCALE_MODEL` | — |
| Output 1 | `latent` | `LATENT` | Latent samples |
| Output 2 | `video_latent` | `LATENT` | Latent samples |
| Output 3 | `audio_latent` | `LATENT` | Latent samples |
| Output 4 | `width` | `INT` | Integer |
| Output 5 | `height` | `INT` | Integer |

</details>

<a name="node-3"></a>

<details>
<summary>PainterSamplerLTXV</summary>

Workflow ID `PainterSamplerLTXV` · Menu `sampling`

![PainterSamplerLTXV · wiring diagram](docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `add_noise` | `COMBO` | Dropdown |
| Required | `noise_seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `start_at_step` | `INT` | 0 to 10000 |
| Required | `end_at_step` | `INT` | 0 to 10000 |
| Required | `return_noise` | `COMBO` | Dropdown |
| Optional | `video_latent` | `LATENT` | Latent samples |
| Optional | `audio_latent` | `LATENT` | Latent samples |
| Optional | `sigmas` | `SIGMAS` | Sigma schedule |
| Output 1 | `latent` | `LATENT` | Latent samples |
| Output 2 | `video_latent` | `LATENT` | Latent samples |
| Output 3 | `audio_latent` | `LATENT` | Latent samples |

</details>

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
