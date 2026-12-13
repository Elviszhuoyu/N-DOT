**English** | [简体中文](README_CN.md)

# N·DOT

[![Live Studio](docs/showcase/live-studio.svg)](https://ndot.zhuoyulabs.com/?lang=en)

Try a shader in the browser, change one thing, then bring the result into Unreal Engine as an editable material graph.

[Open the studio](https://ndot.zhuoyulabs.com/?lang=en) · [Try a terrain scan](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=fx-survey) · [Paint a flow map](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=noise-lab&id=eddy&brush=1&channel=flow&motion=0)

N·DOT runs in a WebGL 2 browser. The portable edition fits in one HTML file and works offline. This public repository contains the guide and screenshots. Source code and binaries are not included.

<p>
  <img width="74%" src="docs/showcase/studio.png" alt="N·DOT desktop studio with iridescent knot and six experiments">
  <img width="22.8%" src="docs/showcase/studio-mobile.png" alt="Mobile studio with five floating controls">
</p>

## 62 interactive shaders you can take apart

Start with the [delayed damage bar](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=fx-damage). Lower the health value and watch the striped section catch up. Open **Engine setup**, copy the native UE nodes and paste them into an empty Material Editor graph. Use the **User Interface** domain and connect the color output to **Final Color**.

| WebGL · Browser preview | UE 5.6.1 · Native material output |
|:--:|:--:|
| ![WebGL health bar with a striped damage trail](docs/showcase/web-health-54.png) | ![UE render target captured after pasting and compiling the native graph](docs/showcase/ue56-health-54.png) |

<!-- Optional full Material Editor screenshot for this test. Save as docs/showcase/ue56-material-editor.png, hide private paths and show the same Health, Loss and Age. -->

Both views use 54% health and a 32-point loss at the start of the hit. Compare the end of the green bar and the width of the orange trail. The UE image is a render target from the compiled graph. The browser adds a numeric readout and tick marks. In Unreal, put those in UMG.

**105 native node graphs** use editable material expressions. **119 HLSL Custom groups** package code with wired inputs. Those counts include variants and tools outside the shader library. Choose the native graph to follow the math, or Custom to edit HLSL. Check the wiring note for required textures, material domain and outputs.

Other starting points include [Pre-Z layered transparency](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=prez-layered-translucency) and [terrain pulse scanning](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=fx-survey). Try the scan on a slope. A flat plane has no elevation changes to reveal. The terrain, beacon and outline use separate materials.

<details>
<summary>UE 5.6.1 · How the same scan reveals four hidden beacons</summary>

This test scene isolates the material on a small ridge. Four beacon meshes share the ground’s scan origin and radius. Increasing the radius brings two and then four beacons into range.

| 0.52 m | 1.62 m | 2.38 m |
|:--:|:--:|:--:|
| ![0](docs/showcase/ue56-ridge-52.png) | ![2](docs/showcase/ue56-ridge-162.png) | ![4](docs/showcase/ue56-ridge-238.png) |

</details>

## Bake animation and face shadows in the browser

- [GLB → VAT](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=vat) · Play the silk sample or import an animated GLB. Set the sample rate and bake. Export the mesh with its displacement and normal maps. Keep the lookup UVs intact when importing.
- [OBJ → Face SDF](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=anime-face-sdf) · Load a UV-mapped face, rotate the light and inspect the shadow edge. Export a single angle, a 16-view atlas or the two-direction threshold map.

![VAT playback, sampling rate and texture dimensions](docs/showcase/vat-baker.png)

## 20 texture patterns, five outputs

[Draw a current](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=noise-lab&id=eddy&brush=1&channel=flow&motion=0) and select **Flow preview**. Switch patterns to see the same strokes push a different surface. Try [terrain contours](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=noise-lab&id=contours) for a graphic height mask. The five outputs are height, normal, curvature, ambient occlusion and flow map. Export the channel you need as PNG.

![A four-stroke flow field painted in N·DOT](docs/showcase/flow-map.png)

## Leave tracks in grass, then move up to the valley

[Drag through grass](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=pipelines&id=accumulate) to see how a render target keeps a trail after the cursor moves on. Compare the reset and fade behavior with snow and tire tracks. In the [four-season valley](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=landscape-ppv&id=valley), switch from rain to snow, then open [ink wash](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=landscape-ppv&id=wash) and move the camera to see the brushwork follow the terrain.

![Ink wash on a moving 3D landscape](docs/showcase/ink-valley.png)

## Compare two finishes under the same light

[Open the A/B desk](https://ndot.zhuoyulabs.com/?lang=en&page=studio&tab=compare). Load a local GLB or OBJ, add an HDR environment and swap textures or change roughness. Keep the lighting fixed while comparing the highlight. A shared experiment link won't include your files.

## Find the draw call and check the budget

[RenderDoc notes for UE 5.5](https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=renderdoc) walk through capture pitfalls. The [budget tools](https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=budget&id=memory) cover texture memory, texel density, frame time and LODs. For travel or a studio network without internet access, open the portable HTML locally. Scripts, fonts and lighting data are bundled with it.

## Five-minute feature map

| Workspace | Who it's for | First thing to try |
|---|---|---|
| [01 Studio](https://ndot.zhuoyulabs.com/?lang=en&page=studio&tab=compare) | LookDev artists | Compare two finishes on the same mesh |
| [02 Shaders](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=prez-layered-translucency) | Material artists and TAs | Inspect a depth prepass and copy the graph |
| [03 Optics](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=noise-lab&id=eddy&brush=1&channel=flow&motion=0) | Texture and VFX artists | Paint direction vectors and export a map |
| [04 Profiling](https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=renderdoc) | Rendering and performance teams | Trace a bad pixel back to its draw |
| [05 Prompts](https://ndot.zhuoyulabs.com/?lang=en&page=prompts&tab=workbench) | Artists writing technical briefs | Add project constraints to a prompt |

Use **?** for shortcuts or **Ctrl+K** to search. English covers controls, titles and summaries. Original Chinese prompt bodies and longer capture notes are marked in place.

## What we verified

- **Unreal Engine 5.6.1** · On Windows with D3D11 / SM5, the two test runs covered 105 native graphs and 119 Custom groups. We imported the graphs, connected outputs, supplied test textures where needed, compiled, saved and reopened the materials. WebGL shows the technique. Lighting, mesh UVs, textures and post-processing still affect the final image.
- **Android Vulkan** · One Adreno 750 phone ran a UE 5.8.4 valley test at 3200 × 1440 with 2,698 trees. Median GPU time was 12.68 ms for the base scene and 14.36 ms with ink wash and a 2 px outline. We discarded the first 300 of 1,020 frames per setting. These numbers describe that UE scene only.
- **Offline** · Local Chrome tests opened the single HTML file with the network disabled. No CDN is required.
- **Unity** · URP examples are integration references. Selected HLSL snippets passed static DXC checks. Unity Editor and device tests are pending.

[Zhuoyu Labs](https://work.zhuoyulabs.com/) · [Author on GitHub](https://github.com/Elviszhuoyu) · [Sphere icon by Gravity UI](https://github.com/gravity-ui/icons/blob/main/LICENSE)
