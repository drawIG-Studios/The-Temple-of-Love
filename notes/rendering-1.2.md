# Rendering checks for 1.2

## Forest Temple flyover

Godot 4.4.1 Compatibility, Linux, Mesa llvmpipe software rasterization, 1280 × 720. Same camera times on the first stretch of the road. Each sample repeats a short five-position path three times after five warm-up frames. The timer starts after camera placement and stops after the draw. These values exclude loading, player interaction and most gameplay logic. Smaller values are better.

| Profile | Version | Median frame time, ms | Mean draws | Mean primitives |
|---|---|---:|---:|---:|
| Balanced | 1.1 | 1290 | 800 | 1,829,143 |
| Balanced | 1.2 | 984 | 438 | 552,826 |
| High | 1.1 | 5883 | 884 | 2,027,888 |
| High | 1.2 | 1280 | 488 | 637,107 |

The Balanced median was about 24% lower and mean draws fell about 45%. High changed from 2× MSAA to the Edge filter. The High comparison includes this quality tradeoff. Software rendering is particularly sensitive to multisampling. The table cannot predict FPS on a Radeon or Intel GPU. The test is a short sample and does not establish frame pacing during a fight.

## Changes and tradeoffs

- Separate 3D rendering from the interface. Display text is drawn after the world. World sharpening samples adjacent texels. The Edge filter uses contrast and directional differences to soften jagged edges.
- Split decorative meshes into 55 m regions. Keep major silhouettes and limit small trim, distant plant geometry and shadows. Low and medium shadows use one directional pass.
- Update low-resolution mirrors every other frame with immediate refresh on cuts. At high road camera elevations, fade out wet stone reflections before disabling the extra pass. Cinematic retains its reflection pass. Static menus suspend world rendering.
- The optimization video informed the tests of visibility and work scheduling. The game generates layouts at runtime, so this release does not bake a whole-level lightmap. The enemies steer directly without doing path searches each frame. VSync remains optional.

## Hardware playtest

Check both a fight and a valley walk in the same window size, with the laptop plugged in. Compare uncapped runs with the same VSync setting, then check frame pacing at 30 FPS. Record drops during a dragon summon separately. Verify text and health bars while switching between 540p and native. The title, pause and settings screens use a separate 60 FPS limit.

## Packaged build and visual checks

The original Windows verification run verified the 1.2 ZIP and ran the packaged executable headlessly against 30 bosses and 10 guardians. Graphical checks ran separately on Linux. The reflection test waits for a fresh texture after a profile switch and measures brightness over the lake to catch an uninitialized reflection. A separate input test drags all five sliders and checks the mixer gain and mute state.
