<div align="center">

![Absidian Aurora · Windows x64 · DX12](aurora.svg)

[![Latest release](https://img.shields.io/github/v/release/Stervakim/Absidian-Aurora?label=release&color=bc9aff&style=flat-square)](https://github.com/Stervakim/Absidian-Aurora/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Stervakim/Absidian-Aurora/total?label=downloads&color=ff95b7&style=flat-square)](https://github.com/Stervakim/Absidian-Aurora/releases)
[![Absidian](https://doesleonidaboot.com/badge/absidian.svg)](https://doesleonidaboot.com/project/absidian)

[Русский](README.md) · **English** · [Support the project](https://app.lava.top/absidian)

[Download](#download) · [Cores](#choosing-a-core) · [What's new](#whats-new-in-033) · [Interface](#aurora-and-keyboard-shortcuts) · [Performance](#absidian-v031-performance) · [License](#license)

</div>

> **[Absidian has moved to Gitea ↗](https://38.180.3.241/tienne001/Absidian)**
> Gitea is the main project server. Until build 0.3.3 appears there, download it manually from [GitHub](https://github.com/Stervakim/Absidian-Aurora/releases/tag/v0.3.3) or [GitLab](https://gitlab.com/kalabuxov.a1/absidian/-/releases/v0.3.3).

# Absidian

Absidian is an experimental compatibility layer between Xbox APIs and Windows x64. It translates graphics commands into DirectX 12. Use the **Aurora** launcher to select a core, adjust graphics settings and choose cache folders.

## Download

**[Absidian Aurora 0.3.3 for Windows x64 ↗](https://github.com/Stervakim/Absidian-Aurora/releases/tag/v0.3.3)**

- Get **absidian-win64.zip**. The "Source code" archives only contain this repository's documentation.
- Recommended driver: **NVIDIA GeForce Game Ready 617.42**. We advise against playing on **621.47**.
- This repository does not contain the engine source code.

> [!IMPORTANT]
> **Texture Cache V2 in 0.3.3:** let the cache warm up until its counter reaches at least **1,000**. Until then, visual artifacts may appear, particularly on roads and while the world is streaming in.

## Choosing a core

| Core | When to use it | What to expect |
| --- | --- | --- |
| **Absidian** | Standard DirectX 12 rendering | Start here for performance testing and hardware ray tracing. A compatibility mode is available for DXR 1.0 GPUs. |
| **Aura** | Experimental DXR 1.0 (Soft RT) | Uses separate shaders and a dedicated cache. Some lighting and reflections depend on what is visible in the frame. |

> [!WARNING]
> In Aura, fullscreen HDR can look dim after Alt+Enter. Try windowed mode. Reflections can show artifacts near the edges of the screen.

## What's new in 0.3.3

- **Aura** is back in the archive; the main core gained a compatibility mode for DXR 1.0.
- **Graphics:** unfiltered and detailed reflections, one preset for graphics, console profile and world detail.
- **Shaders:** interrupted preparation can be resumed; the benchmark warms the cache first.
- **Launcher:** update mirrors and a choice of stable version or commit.

[Full changelog (in Russian)](https://github.com/Stervakim/Absidian-Aurora/releases/tag/v0.3.3)

## Aurora and keyboard shortcuts

![Aurora launcher](launcher-v0.2.5-en.png)

| F9 · Performance | F10 · Settings |
| :---: | :---: |
| ![Performance monitor](f9-v0.2.5-ru.png) | ![Graphics panel](f10-v0.2.5-ru.png) |
| Frame time, CPU and GPU load, video memory and cache warmup | Graphics, HDR, advanced options and controls |

*Screenshots show the 0.2.5 interface (F9 and F10 panels in Russian). The panels display sample data.*

## Absidian v0.3.1 performance

**29.96 base FPS on average with a 30 FPS cap** over 15 minutes of play. The longest frame took 67 ms; no frame exceeded 100 ms.

Maintainer's test: Ryzen 5 5600, RTX 5060 Ti 16 GB, 32 GB DDR4-2400, Windows 11. Xbox Series X profile, 2560×1440 HDR10, DLSS Ultra Quality (1968×1104 internal), hardware RT and Ray Reconstruction, F10 distance at 100% throughout. DLSS FG ×4 was selected; generated frames are not counted in base FPS.

Texture Cache V2: 4,610 hits out of 7,178 requests (64.2%, cumulative counter). As observed by the maintainer, RAM averaged 8 GB; video memory was 10.9 GB and never above 12 GB.

[Full report and settings (in Russian)](docs/benchmarks/absidian-v0.3.1-playtest-2026-12-23-0935-0950-msk.md) · [Benchmark log](docs/benchmarks/Absidian-0.3.1-2026-12-23-0935-0950-MSK.txt)

### Comparing two versions

1. Match the core, resolution, graphics preset and scene. Disable frame generation to measure base FPS.
2. Let shaders warm up, then repeat the same route with a warm cache.
3. Record mean base FPS, slow frame times and video memory use. Include the driver and build versions.

Our target is a steady **30 base FPS**. Performance varies with hardware, settings and scene.

## Support the project

<div align="center">

[![Support Absidian on Lava](support.svg)](https://app.lava.top/absidian)

</div>

## License

The [Absidian Aurora License 1.0](LICENSE-Absidian-Aurora.txt) permits use, modification, and redistribution of independently authored material, including for commercial purposes, with attribution and notices preserved. It applies only to material its copyright holder expressly designates under this license. Third-party components and GPL-covered code retain their own licenses and notices.
