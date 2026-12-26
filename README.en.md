![Absidian Aurora · Windows x64 · DX12](aurora.svg)

[![Support Absidian on Lava](support.svg)](https://app.lava.top/absidian)

[Русский](README.md) · **English** · [Support the project](https://app.lava.top/absidian)

[![Absidian](https://doesleonidaboot.com/badge/absidian.svg)](https://doesleonidaboot.com/project/absidian)

# Absidian

Absidian is an experimental compatibility layer between Xbox APIs and Windows x64. It translates graphics commands into DirectX 12. Use the **Aurora** launcher to select a core, adjust graphics settings and choose cache folders.

The current version is **0.3.6**. [Download the Windows x64 release](https://github.com/Stervakim/Absidian-Aurora/releases/tag/v0.3.6). The source code of this version is in the [v0.3.6 release](https://github.com/Stervakim/Absidian-Aurora/releases/tag/v0.3.6), file `Absidian-0.3.6-source-c7376ac.zip`.

## Choosing a core

| Core | When to use it | What to expect |
| --- | --- | --- |
| **Absidian** | Standard DirectX 12 rendering | Start here for performance testing and hardware ray tracing on supported GPUs. |
| **Aura** | Experimental DXR 1.0 (Soft RT) | Uses separate shaders and a dedicated cache. Some lighting and reflections depend on what is visible in the frame. |

> [!WARNING]
> In Aura, fullscreen HDR can look dim after Alt+Enter. Try windowed mode. Reflections can show artifacts near the edges of the screen.

## Version 0.3.6

A big update: 54 files, about 2,500 new lines, almost five thousand automated tests and many measured runs through downtown Vice City. Thank you to our testers: many of the fixes grew out of your logs and screenshots.

**Picture**
- No more ragged squares at the edge of spotlights at night.
- Fewer black dots with Ray Reconstruction: broken pixels take the colour of their neighbours.
- Hair is shadowed in the sun while ray-traced shadows are Low.
- Series S: the game's own extra texture sharpening is left out under DLSS, FSR and XeSS.

**Performance**
- The core is built with a profile of the running game.
- The GPU keeps its clocks up behind menus and black screens, for a limited time.
- The rain fix no longer spends processor time on needless memory queries.

**Stability**
- On NVIDIA cards the driver now gives the game 2048 MB for shaders instead of 512. This is meant to prevent the `0x887A0005` crash. Windows asks for administrator rights once, at the first launch of the game.

**Launcher**
- Updating in place recognises the Aura core of 0.3.2, 0.3.3 and 0.3.4.
- Coming from 0.3.4, no full shader warm-up is needed unless the driver changed.

The picture, performance and stability changes are in the ordinary Absidian core. The Aura code is unchanged in this version.

[Release page for v0.3.6](https://github.com/Stervakim/Absidian-Aurora/releases/tag/v0.3.6) · [Audit (Russian)](https://github.com/Stervakim/Absidian-Aurora/releases/download/v0.3.6/AUDIT-0.3.6.ru.md)

> [!NOTE]
> The `0x887A0005` crash is still possible, and the fix is still being checked in long sessions. Close RTSS (RivaTuner) when you use frame generation. Choose the DLSS mode in the launcher before you start the game.

### Updating

1. Close the game and the launcher and copy the `data` folder: it holds your saves and settings.
2. Take the update in Aurora, or download `absidian-win64.zip` and extract it to a separate folder.
3. After a manual install, bring your cache over: **System → Import cache**.

<details><summary>What 0.3.4 brought</summary>

- The cache of decoded data stopped rewriting tens of gigabytes on disk, with fewer freezes while driving.
- New Aurora: sections on the left, search from every page and an explanation for each setting.
- F10 opens on the right at full height, F9 stays in its place.
- The VIrage benchmark downloads and starts again.

</details>

## Aurora and keyboard shortcuts

![Aurora launcher](launcher-v0.3.6-en.png)

| F9 · Performance | F10 · Settings |
| --- | --- |
| ![Performance monitor](f9-v0.3.6-ru.png) | ![Graphics panel](f10-v0.3.6-ru.png) |
| Frame time, CPU and GPU load, video memory and cache warmup | Graphics, HDR, advanced options and controls |

*Interface of version 0.3.6. The F9 and F10 panels show sample values.*

## Comparing two versions

1. Match the core, resolution, graphics preset and scene. Disable frame generation to measure base FPS.
2. Let shaders warm up, then repeat the same route with a warm cache.
3. Record mean base FPS, slow frame times and video memory use. Include the driver and build versions.

Our target is a steady **30 base FPS**. Performance varies with hardware, settings and scene.


## License

The [Absidian Aurora License 1.0](LICENSE-Absidian-Aurora.txt) permits use, modification, and redistribution of independently authored material, including for commercial purposes, with attribution and notices preserved. It applies only to material its copyright holder expressly designates under this license. Third-party components and GPL-covered code retain their own licenses and notices.
