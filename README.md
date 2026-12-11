# 🍓 Comfyture

Comfyture is a ready to use Docker image and compose stack designed to simplify running [ComfyUI](https://github.com/Comfy-Org/ComfyUI) with NVIDIA GPU acceleration. Unlike traditional setups, this stack eliminates complex configuration steps while pre-installing 20+ extensions (custom nodes).

> [!IMPORTANT]
> While functional, this project is still under active development and may have bugs during use.

![Screenshot](https://github.com/bigbrozer/comfyture/raw/main/.readme/comfyture-screenshot-001_reduced-fs8.png)

Contents:

* [Features](#features)
* [Requirements](#requirements)
* [Usage](#usage)
  * [Setting up](#setting-up)
  * [Generate your first image](#generate-your-first-image)
* [Pre-installed extensions](#pre-installed-extensions)
* [Configuration](#configuration)
  * [ComfyUI arguments](#comfyui-arguments)
  * [Envionment variables](#envionment-variables)
  * [Data storage](#data-storage)
* [License](#license)

## Features

* Easy to run ComfyUI from Docker.
* GPU-accelerated (Nvidia CUDA only).
* Flash Attention support (v2 / v3).
* ~~Sage Attention support (v2)~~ -- **REMOVED, need refactoring**.
* Triton support.
* [New Manager](https://blog.comfy.org/p/meet-the-new-comfyui-manager) enabled by default.
* Do not run as root, UID/GID are configurables.
* A set of [pre-installed extensions](#pre-installed-extensions).
* Custom patch extensions support (see [`patches/README.md`](patches/README.md)).

> [!WARNING]
> This project does not provide models, you must download those manually and put them in `./data/models`.

## Requirements

> [!NOTE]
> This project has been tested using [Archlinux](https://archlinux.org/) BTW.

* [Docker Compose](https://docs.docker.com/compose/install/)
* Docker with [Nvidia runtime support](https://wiki.archlinux.org/title/Docker#Run_GPU_accelerated_Docker_containers_with_NVIDIA_GPUs) (run `docker info`):

  ```plain
  CDI spec directories:
  /etc/cdi
  /var/run/cdi
  Discovered Devices:
  cdi: nvidia.com/gpu=0
  cdi: nvidia.com/gpu=GPU-be3cb206-b9c5-80bf-ee15-811189491961
  cdi: nvidia.com/gpu=all
  Runtimes: nvidia runc io.containerd.runc.v2
  ```

## Usage

### Setting up

Download `compose.yaml`:

```sh
curl -SL -o compose.yaml https://raw.githubusercontent.com/bigbrozer/comfyture/refs/heads/main/compose.yaml
```

Create `data` directory to persist all data:

```sh
mkdir data
```

Adapt the compose file to your need.

Run:

```sh
docker compose up -d
```

### Generate your first image

Open you browser on [http://localhost:8188](http://localhost:8188).

Follow the guide to [generate your first image](https://docs.comfy.org/get_started/first_generation).

Enjoy !

## Pre-installed extensions

By default, Comfyture comes with 20+ pre-installed extensions (custom nodes) to enhance your experience with ComfyUI. These extensions cover a wide range of functionalities, from advanced image processing to video generation and more.

> [!TIP]
> You will see those extension as installed state from the Manager UI. There is no way to uninstall them right now but you can disable them from the Manager UI.

Here is the list of pre-installed extensions:

| Extension                                                                                             | Description                                                                                                    |
|-------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| [1038lab/ComfyUI-QwenVL](https://github.com/1038lab/ComfyUI-QwenVL)                                   | Integrates the powerful Qwen-VL models.                                                                        |
| [1038lab/ComfyUI-RMBG](https://github.com/1038lab/ComfyUI-RMBG)                                       | Advanced image background removal and precise segmentation of objects, faces, clothing, and fashion elements.  |
| [Acly/comfyui-inpaint-nodes](https://github.com/Acly/comfyui-inpaint-nodes)                           | Inpainting nodes for ComfyUI.                                                                                  |
| [Acly/comfyui-tooling-nodes](https://github.com/Acly/comfyui-tooling-nodes)                           | Utility and tooling nodes for ComfyUI.                                                                         |
| [city96/ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF)                                         | Nodes for working with GGUF models in ComfyUI.                                                                 |
| [ClownsharkBatwing/RES4LYF](https://github.com/ClownsharkBatwing/RES4LYF)                             | Advanced sampling nodes with 69+ selectable samplers, regional/temporal conditioning, and style transfer.      |
| [cubiq/ComfyUI_essentials](https://github.com/cubiq/ComfyUI_essentials)                               | Essential nodes and utilities for ComfyUI.                                                                     |
| [cubiq/ComfyUI_IPAdapter_plus](https://github.com/cubiq/ComfyUI_IPAdapter_plus)                       | IPAdapter Plus nodes for ComfyUI.                                                                              |
| [ethanfel/ComfyUI-Krea2TextEncoder](https://github.com/ethanfel/ComfyUI-Krea2TextEncoder)             | Vision-aware text conditioning for Krea2, feeding reference images through the Qwen3-VL vision path.           |
| [Fannovel16/comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux)             | Auxiliary ControlNet nodes for ComfyUI.                                                                        |
| [Fannovel16/ComfyUI-Frame-Interpolation](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation)   | Video frame interpolation nodes for ComfyUI (RIFE, FILM, GMFSS Fortuna, and more).                             |
| [Firetheft/ComfyUI_Local_Image_Gallery](https://github.com/Firetheft/ComfyUI_Local_Image_Gallery)     | A local image gallery node for ComfyUI.                                                                        |
| [FizzleDorf/ComfyUI_FizzNodes](https://github.com/FizzleDorf/ComfyUI_FizzNodes)                       | A set of useful and specialized nodes for ComfyUI.                                                             |
| [Jonseed/ComfyUI-Detail-Daemon](https://github.com/Jonseed/ComfyUI-Detail-Daemon)                     | Adjust sigmas that generally enhance details.                                                                  |
| [kandinskylab/kandinsky-image-sr](https://github.com/kandinskylab/kandinsky-image-sr)                 | Native-resolution enhancement and 2x/4x upscaling with Kandinsky ImageSR 2.0.                                  |
| [kijai/ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes)                                     | A collection of useful nodes created by kijai.                                                                 |
| [kijai/ComfyUI-segment-anything-2](https://github.com/kijai/ComfyUI-segment-anything-2)               | Another implementation of Segment Anything nodes for ComfyUI.                                                  |
| [kijai/ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper)                     | Nodes for wrapping and processing video in ComfyUI.                                                            |
| [Kosinkadink/ComfyUI-Advanced-ControlNet](https://github.com/Kosinkadink/ComfyUI-Advanced-ControlNet) | Advanced ControlNet nodes for ComfyUI.                                                                         |
| [Kosinkadink/ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite)       | A suite of nodes for video processing in ComfyUI.                                                              |
| [lbouaraba/comfyui-krea2edit](https://github.com/lbouaraba/comfyui-krea2edit)                         | Instruction-based, identity-preserving image editing using Krea 2 with a specialized LoRA.                     |
| [Lightricks/ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo)                         | A collection of powerful custom nodes that extend ComfyUI's capabilities for the LTX-2 video generation model. |
| [lquesada/ComfyUI-Inpaint-CropAndStitch](https://github.com/lquesada/ComfyUI-Inpaint-CropAndStitch)   | Crop before sampling and stitch back after sampling to speed up inpainting.                                    |
| [ltdrdata/ComfyUI-Impact-Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack)                       | A comprehensive pack of nodes for ComfyUI.                                                                     |
| [ltdrdata/ComfyUI-Impact-Subpack](https://github.com/ltdrdata/ComfyUI-Impact-Subpack)                 | A smaller subset of nodes from the Impact pack for ComfyUI.                                                    |
| [nomadoor/ComfyUI-Smart-Guides](https://github.com/nomadoor/ComfyUI-Smart-Guides)                     | Smart canvas guides: snap nodes to wires and node edges, align and evenly space selections.                    |
| [numz/ComfyUI-SeedVR2_VideoUpscaler](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler)           | Official SeedVR2 diffusion-based video and image upscaler for ComfyUI.                                         |
| [PozzettiAndrea/ComfyUI-DepthAnythingV3](https://github.com/PozzettiAndrea/ComfyUI-DepthAnythingV3)   | Nodes to support DepthAnything V3 model in ComfyUI.                                                            |
| [pythongosssss/ComfyUI-Custom-Scripts](https://github.com/pythongosssss/ComfyUI-Custom-Scripts)       | A collection of custom scripts for ComfyUI.                                                                    |
| [rgthree/rgthree-comfy](https://github.com/rgthree/rgthree-comfy)                                     | Nodes and tools from the rgthree ecosystem for ComfyUI.                                                        |
| [scraed/LanPaint](https://github.com/scraed/LanPaint)                                                 | Universally applicable inpainting ability for every model.                                                     |
| [ssitu/ComfyUI_UltimateSDUpscale](https://github.com/ssitu/ComfyUI_UltimateSDUpscale)                 | Advanced upscaling nodes for Stable Diffusion in ComfyUI.                                                      |
| [stavsap/comfyui-ollama](https://github.com/stavsap/comfyui-ollama)                                   | Ollama integration for ComfyUI.                                                                                |
| [storyicon/comfyui_segment_anything](https://github.com/storyicon/comfyui_segment_anything)           | Segment Anything model integration for ComfyUI.                                                                |
| [willmiao/ComfyUI-Lora-Manager](https://github.com/willmiao/ComfyUI-Lora-Manager)                     | Organize, preview, and integrate LoRA models with metadata and workflow support.                               |
| [yolain/ComfyUI-Easy-Use](https://github.com/yolain/ComfyUI-Easy-Use)                                 | Optimizations and integrations of commonly used nodes to make ComfyUI easier to use.                           |

## Configuration

### ComfyUI arguments

A default set of arguments are passed to ComfyUI by default:

```plain
--verbose
--listen=0.0.0.0
--disable-auto-launch
--multi-user
--preview-method=latent2rgb
--enable-manager
```

You can add [extra arguments](https://docs.comfy.org/interface/settings/server-config) to ComfyUI. Creates `extra.yaml`:

```yaml
# Example to enable flash attention
services:
  comfyui:
    command:
      - "--enable-flash-attention"
```

Then run the stack with:

```sh
docker compose -f compose.yaml -f extra.yaml up -d
```

If you do not like the default arguments, switch them off by setting `COMFYUI_NO_DEFAULTS=true`. See below.

### Envionment variables

You can use these variables in `compose.yaml`.

| Variable                   | Default                                | Description                                                                                                                  |
|----------------------------|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| PUID                       | `1000`                                 | Set the User ID for files.                                                                                                   |
| PGID                       | `1000`                                 | Set the Group ID for files.                                                                                                  |
| COMFYUI_NO_DEFAULTS        | `false`                                | If `true`, disable default arguments, see how to pass [your own arguments to ComfyUI](#comfyui-arguments).                   |
| LORA_MANAGER_ALLOWED_HOSTS | `localhost`                            | Comma-separated hostnames allowed to reach the [ComfyUI-Lora-Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) API. |
| LORA_MANAGER_SETTINGS_DIR  | `/opt/comfyui/app/user/__lora_manager` | Where [ComfyUI-Lora-Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) stores its settings and caches.               |

> [!WARNING]
> If you access ComfyUI through a custom domain (e.g. behind a reverse proxy), add it to `LORA_MANAGER_ALLOWED_HOSTS` (e.g. `localhost,comfy.example.com`), otherwise every LoRA Manager API call fails with `403 Forbidden Host header`.
> Use exact hostnames only: no scheme, port, path or wildcard. The reverse proxy must also preserve the original `Host` header.

### Data storage

By default, the local `./data` directory will contain everything for ComfyUI. You can customize the `compose.yaml` file to your needs.

| Host Folder           | Target Mount Point              | Description                                  |
|-----------------------|---------------------------------|----------------------------------------------|
| `./data/python`       | `/opt/comfyui/python`           | Persist Python venv & cache for fast startup |
| `./data/custom_nodes` | `/opt/comfyui/app/custom_nodes` | Persist custom nodes installations           |
| `./data/models`       | `/opt/comfyui/app/models`       | Persist models                               |
| `./data/input`        | `/opt/comfyui/app/input`        | Persist input images                         |
| `./data/output`       | `/opt/comfyui/app/output`       | Persist output images                        |
| `./data/profiles`     | `/opt/comfyui/app/user`         | Persist user profiles                        |

## Versioning

Releases follow [CalVer](https://calver.org/) using the `YY.M.MICRO` scheme (e.g. `26.11.0`, `26.11.1`, `26.12.0`), where `MICRO` is reset every month. Each release is published on Docker Hub with the following tags:

* `YY.M.MICRO`: the exact release (e.g. `26.11.1`).
* `YY.M`: the latest release of that month (e.g. `26.11`).
* `latest`: the latest release.

> ℹ️ *Note: releases up to `0.42.0` used [SemVer](https://semver.org/).*

## License

This project is licensed under the MIT License ([LICENSE](LICENSE)).

> ℹ️ *Note: This image uses NVIDIA's official CUDA runtime. Requires GPU hardware and NVIDIA drivers for proper operation.*
