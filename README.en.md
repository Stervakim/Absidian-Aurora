[![Support Absidian on Lava](support.svg)](https://app.lava.top/absidian)

[Русский](README.md) · **English** · [Support the project](https://app.lava.top/absidian)

![Absidian Aurora · Windows x64 · DX12](aurora.svg)

[![Absidian](https://doesleonidaboot.com/badge/absidian.svg)](https://doesleonidaboot.com/project/absidian)

# Absidian

Absidian is an experimental compatibility layer between Xbox APIs and Windows x64. It translates graphics commands into DirectX 12. Use the **Aurora** launcher to select a core, adjust graphics settings and choose cache folders.

This repository contains documentation for **0.2.8**. It includes no installers or engine source code.

## Choosing a core

| Core | When to use it | What to expect |
| --- | --- | --- |
| **Absidian** | Standard DirectX 12 rendering | Start here for performance testing and hardware ray tracing on supported GPUs. |
| **Aura** | Experimental DXR 1.0 (Soft RT) | Uses separate shaders and a dedicated cache. Some lighting and reflections depend on what is visible in the frame. |

> [!WARNING]
> In Aura, fullscreen HDR can look dim after Alt+Enter. Try windowed mode. Reflections can show artifacts near the edges of the screen.

## Changes in 0.2.8

The standard core reuses command preparation buffers, reduces redundant worker wakeups and limits temporary memory during texture streaming. The balanced profile adjusts decoding during simulation on six-core CPUs. The eight-core profile retains its previous thread allocation.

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
