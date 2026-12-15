# PainterLTXV2

简体中文 · [English](README.en.md)

## 简介

为 LTX 视频生成准备首尾帧约束和音视频潜变量。

**主要功能**

- 可同时指定首帧和尾帧
- 支持联合潜变量及独立的音频、视频潜变量输出
- 采样器可指定起止步数和自定义噪声序列

<a name="catalog"></a>

[查看全部 3 个节点及接线图](#ports)

## 示例

<details>
<summary>指定首尾帧并生成音视频</summary>

指定首尾画面后，按目标时长和帧率设置视频帧数。构建音视频联合潜变量并送入采样器，采样结束后分别解码画面和音频。

相关节点　[Painter LTX2V](#node-1) · [PainterSamplerLTXV](#node-3)

![指定首尾帧并生成音视频](docs-cn/art/workflow.svg)

![Painter LTX2V 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>初始化视频潜变量</summary>

使用 `pixel_space` VAE 为 `64 × 64` 的视频初始化潜变量，设置为 `9` 帧、每秒 `24` 帧。

示例节点　[Painter LTX2V](#node-1)

![初始化视频潜变量](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

[初始化视频潜变量 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/152-ltx-video-latent.json)

预览文本应包含 `'noise_mask': tensor`。

[分两阶段生成并放大带声视频 · JSON](LTXV-workflow.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-painterltxv2-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Painter LTX2V`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Painter LTX2V</summary>

工作流标识 `PainterLTX2V`　·　菜单 `latent/video/ltxv`

![Painter LTX2V · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `video_vae` | `VAE` | 图像编解码器 |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `length` | `INT` | 1 ～ 1024 |
| 必填 | `frame_rate` | `FLOAT` | 1.0 ～ 120.0 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 可选 | `audio_vae` | `VAE` | 图像编解码器 |
| 可选 | `start_image` | `IMAGE` | 图像批次 |
| 可选 | `end_image` | `IMAGE` | 图像批次 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `video_latent` | `LATENT` | 潜空间样本 |
| 输出 3 | `audio_latent` | `LATENT` | 潜空间样本 |

</details>

<a name="node-2"></a>

<details>
<summary>Painter LTX2V Plus</summary>

工作流标识 `PainterLTX2VPlus`　·　菜单 `latent/video/ltxv`

![Painter LTX2V Plus · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `video_vae` | `VAE` | 图像编解码器 |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `length` | `INT` | 1 ～ 1024 |
| 必填 | `frame_rate` | `FLOAT` | 1.0 ～ 120.0 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 可选 | `audio_vae` | `VAE` | 图像编解码器 |
| 可选 | `start_image` | `IMAGE` | 图像批次 |
| 可选 | `end_image` | `IMAGE` | 图像批次 |
| 可选 | `latent` | `LATENT` | 潜空间样本 |
| 可选 | `upscale_model` | `LATENT_UPSCALE_MODEL` | — |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `video_latent` | `LATENT` | 潜空间样本 |
| 输出 3 | `audio_latent` | `LATENT` | 潜空间样本 |
| 输出 4 | `width` | `INT` | 整数 |
| 输出 5 | `height` | `INT` | 整数 |

</details>

<a name="node-3"></a>

<details>
<summary>PainterSamplerLTXV</summary>

工作流标识 `PainterSamplerLTXV`　·　菜单 `sampling`

![PainterSamplerLTXV · 接线图](docs-cn/art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `add_noise` | `COMBO` | 下拉选项 |
| 必填 | `noise_seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `start_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `end_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `return_noise` | `COMBO` | 下拉选项 |
| 可选 | `video_latent` | `LATENT` | 潜空间样本 |
| 可选 | `audio_latent` | `LATENT` | 潜空间样本 |
| 可选 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `video_latent` | `LATENT` | 潜空间样本 |
| 输出 3 | `audio_latent` | `LATENT` | 潜空间样本 |

</details>

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-painterltxv2-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-PainterLTXV2](https://github.com/princepainter/ComfyUI-PainterLTXV2.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`17` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
