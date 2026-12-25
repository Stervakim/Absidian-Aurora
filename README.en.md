![Absidian Aurora · Windows x64 · DX12](aurora.svg)

[![Support Absidian on Lava](support.svg)](https://app.lava.top/absidian)

[Русский](README.md) · **English** · [Support the project](https://app.lava.top/absidian)

[![Absidian](https://doesleonidaboot.com/badge/absidian.svg)](https://doesleonidaboot.com/project/absidian)

# Absidian

Absidian is an experimental compatibility layer between Xbox APIs and Windows x64. It translates graphics commands into DirectX 12. Use the **Aurora** launcher to select a core, adjust graphics settings and choose cache folders.

The current version is **0.3.4**. [Download the Windows x64 release](https://github.com/Stervakim/Absidian-Aurora/releases/tag/v0.3.4). This repository does not contain the engine source code.

> [!IMPORTANT]
> **Texture Cache V2:** let the cache warm up until its counter reaches at least **1,000**. Until then, visual artifacts may appear, particularly on roads and while the world is streaming in.

## Choosing a core

| Core | When to use it | What to expect |
| --- | --- | --- |
| **Absidian** | Standard DirectX 12 rendering | Start here for performance testing and hardware ray tracing on supported GPUs. |
| **Aura** | Experimental DXR 1.0 (Soft RT) | Uses separate shaders and a dedicated cache. Some lighting and reflections depend on what is visible in the frame. |

> [!WARNING]
> In Aura, fullscreen HDR can look dim after Alt+Enter. Try windowed mode. Reflections can show artifacts near the edges of the screen.

## Version 0.3.4

- **Fewer freezes while driving.** The cache of decoded data no longer rewrites tens of gigabytes on disk.
- **New Aurora:** sections on the left, search from every page and an explanation for each setting.
- **F10** opens on the right at full height, **F9** stays in its place.
- The VIrage benchmark downloads and starts again.

[Release page for v0.3.4](https://github.com/Stervakim/Absidian-Aurora/releases/tag/v0.3.4) · [Checks and measurements (Russian)](https://github.com/Stervakim/Absidian-Aurora/releases/download/v0.3.4/AUDIT-0.3.4.ru.md)

## Aurora and keyboard shortcuts

![Aurora launcher](launcher-v0.2.5-en.png)

| F9 · Performance | F10 · Settings |
| --- | --- |
| ![Performance monitor](f9-v0.2.5-ru.png) | ![Graphics panel](f10-v0.2.5-ru.png) |
| Frame time, CPU and GPU load, video memory and cache warmup | Graphics, HDR, advanced options and controls |

*The screenshots show the 0.2.5 interface. The panels display sample data.*

## Comparing two versions

1. Match the core, resolution, graphics preset and scene. Disable frame generation to measure base FPS.
2. Let shaders warm up, then repeat the same route with a warm cache.
3. Record mean base FPS, slow frame times and video memory use. Include the driver and build versions.

Our target is a steady **30 base FPS**. Performance varies with hardware, settings and scene.


## License

The [Absidian Aurora License 1.0](LICENSE-Absidian-Aurora.txt) permits use, modification, and redistribution of independently authored material, including for commercial purposes, with attribution and notices preserved. It applies only to material its copyright holder expressly designates under this license. Third-party components and GPL-covered code retain their own licenses and notices.
