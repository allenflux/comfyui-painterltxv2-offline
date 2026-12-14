# PainterLTXV2

为 LTX 视频生成准备首尾帧约束和音视频潜变量。可对已有潜变量放大后再采样，并分别取出视频与音频分量进行解码。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/152-ltx-video-latent.json)　·　[打包说明](PACKAGING.md)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["指定首帧和尾帧"] --> B["设定时长对应的帧数"] --> C["构建音视频潜变量"] --> D["采样后分路解码"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.3**　·　**3** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-painterltxv2-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Painter LTX2V**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Painter LTX2V](#node-1) | `PainterLTX2V` | 6 / 3 | `LATENT` |
| [Painter LTX2V Plus](#node-2) | `PainterLTX2VPlus` | 6 / 5 | `LATENT` · `INT` |
| [PainterSamplerLTXV](#node-3) | `PainterSamplerLTXV` | 13 / 3 | `LATENT` |

<a name="node-1"></a>

### Painter LTX2V

工作流标识 `PainterLTX2V`　·　菜单 `latent/video/ltxv`

```mermaid
flowchart LR
    N["Painter LTX2V"]
    A["video_vae · VAE<br/>width · INT<br/>height · INT<br/>length · INT<br/>另有 2 项"] -->|必填| N
    B["audio_vae · VAE<br/>start_image · IMAGE<br/>end_image · IMAGE"] -->|可选| N
    N -->|输出| Z["latent · LATENT<br/>video_latent · LATENT<br/>audio_latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="node-2"></a>

### Painter LTX2V Plus

工作流标识 `PainterLTX2VPlus`　·　菜单 `latent/video/ltxv`

```mermaid
flowchart LR
    N["Painter LTX2V Plus"]
    A["video_vae · VAE<br/>width · INT<br/>height · INT<br/>length · INT<br/>另有 2 项"] -->|必填| N
    B["audio_vae · VAE<br/>start_image · IMAGE<br/>end_image · IMAGE<br/>latent · LATENT<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["latent · LATENT<br/>video_latent · LATENT<br/>audio_latent · LATENT<br/>width · INT<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="node-3"></a>

### PainterSamplerLTXV

工作流标识 `PainterSamplerLTXV`　·　菜单 `sampling`

```mermaid
flowchart LR
    N["PainterSamplerLTXV"]
    A["model · MODEL<br/>add_noise · COMBO<br/>noise_seed · INT<br/>steps · INT<br/>另有 9 项"] -->|必填| N
    B["video_latent · LATENT<br/>audio_latent · LATENT<br/>sigmas · SIGMAS"] -->|可选| N
    N -->|输出| Z["latent · LATENT<br/>video_latent · LATENT<br/>audio_latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="original"></a>

## 原版说明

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
