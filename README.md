**English**　|　[Chinese](README_CN.md)

# N·DOT

Try a material in the browser, then bring its editable graph and textures into the engine.

[Draw a ripple](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=pipelines&id=wave) · [Explore the valley](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=landscape-ppv&id=valley) · [Relight the head](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=anime-face-sdf) · [Open the studio](https://ndot.zhuoyulabs.com/?lang=en)

![Live strokes in WebGL on the left and UE 5.8.4 Play In Editor on the right](docs/showcase/en/water.webp)

**Watch the second ripple after the stroke.** Each side shows 36 captured frames with similar input paths. Refraction, caustics and highlights follow the moving surface. Cross two strokes, release the pointer and watch the waves interfere and decay.

The library contains 62 recipes. Eleven examples across two batches were tested in UE 5.8.4. Their native graphs use **zero Custom expressions** and require no project-specific material functions. The HLSL tab offers a separate Custom route.

## From WebGL to UE 5.8.4

### Four seasons · One viewpoint, three moods

Switch between rain and winter in the [valley](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=landscape-ppv&id=valley), follow the shoreline and snow line, then enable [ink wash](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=landscape-ppv&id=wash). The browser is on the left and native UE materials on the right. The Default Lit terrain graph has 73 expressions.

![After rain, deep winter and ink wash in WebGL and UE](docs/showcase/en/seasons.jpg)

<details>
<summary>Inspect Landscape painting and RVT contact blending</summary>

Paint Wetland and Drainage on the Landscape. Enable Wetness and SnowM in the terrain material instance to adjust moisture and the snow line. Rocks sample the ground through a runtime virtual texture to blend their bases into the soil.

![UE paint weights, RVT contact and a rock close-up in both renderers](docs/showcase/en/layers.jpg)

</details>

### Pulse scan · How the beacons keep their texture

![Browser scan and near and far UE captures](docs/showcase/en/scan.jpg)

[Terrain, beacon and outline](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=fx-survey) use three graphs with 110, 69 and 104 expressions. The mesh keeps its UV shading. Custom Stencil supplies the ID and Custom Depth supplies depth. A four-tap outline runs Before DOF. Write shared Radius and Speed changes to the participating instances together.

<details>
<summary>See the three material tabs and native graph</summary>

![Terrain, beacons, outlines and the graph canvas](docs/showcase/en/passes.jpg)

</details>

### Face SDF v2 · Light the form before painting

![Web profiles and front view above, UE lighting and rotation below](docs/showcase/en/sculpt.jpg)

[Orbit the head](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=anime-face-sdf) to inspect the cheek, jaw and ears, then change the light azimuth. Start with the bare sculpt. Closed lids and bangs are optional. The top row shows the web bust. The lower row tests the exported head shell in UE with 65 native expressions. The ears, neck, line art and fringe belong to the web preview.

![Clear cel, industrial, painterly and clay previews](docs/showcase/en/looks.jpg)

<details>
<summary>Fuse six shadow masks and export both PNG formats</summary>

![Face SDF controls](docs/showcase/en/face.jpg)

Load the six-frame example in multi-frame shadow fusion. White is lit and black is shadowed. A 2D Euclidean distance transform interpolates the boundaries. Export a single-channel SDF or dual thresholds. The latter packs 16 bits per side into R+B and G+A of an RGBA8 PNG. Keep alpha, disable sRGB and use the matching FaceShape.

![Six input masks, fused field and PNG output](docs/showcase/en/fusion.jpg)

</details>

### Four details to compare · Browser above, UE below

![Shield, cooldown, burn dissolve and dual-phase flow](docs/showcase/en/effects.jpg)

[Shield](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=hex-energy-shield) cells break and recover individually. The [cooldown](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=fx-gauge) uses a UMG TextBlock for digits. [Burn dissolve](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=noise-dissolve) uses two-sided Masked with a 0.5 clip. Enable sRGB for BaseTex and disable it on the three vector maps to keep the neutral value at 128.

## Textures, animation and engine setup

### Paint currents and trace contours

Open the [automatic vortex](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=noise-lab&id=eddy&channel=flow&motion=1) and follow the cyan arrows. In [paint mode](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=noise-lab&id=eddy&channel=flow&brush=1&motion=0), drag along a river and play the preview to verify direction. Use [contours](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=noise-lab&id=contours) for height masks.

![Automatic vortex and flow arrows](docs/showcase/en/flow.jpg)

<details>
<summary>See a painted flow field and the contour generator</summary>

![Painted vectors](docs/showcase/en/paint.jpg)

![Terrain contours](docs/showcase/en/contours.jpg)

</details>

### Texture workshop

Build a [flipbook](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=textures&id=flipbook) from a GIF or PNG sequence. In the [RGBA packer](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=textures&id=pack), pick ORM or MaskMap and check channel inversion and alpha. Bake a lookup strip with the [ramp editor](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=textures&id=ramp). In the [tile inspector](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=textures&id=seamless), offset by 50% to bring edges to the center and use the high-contrast 3×3 view to spot repetition.

<details>
<summary>Open all four tool views</summary>

![Flipbook](docs/showcase/en/flipbook.jpg)

![Pack and unpack](docs/showcase/en/pack.jpg)

![Ramp LUT](docs/showcase/en/ramp.jpg)

![Seam test](docs/showcase/en/tile.jpg)

</details>

### Soft VAT for fixed-topology animation

[Bake the wing sample](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=vat) to a reference mesh, position and normal maps, and decoding metadata. Keep vertex order stable. Decode the high and low bytes from the two halves of the PNG using the lookup UV and frame index. The single-UV Unity example uses OBJ. Check X and row orientation after import. Changing topology and rigid fracture need separate workflows.

![Contour rendering and wing VAT in Unity URP](docs/showcase/en/urp.jpg)

<details>
<summary>View browser baking and playback</summary>

![Soft VAT preview](docs/showcase/en/vat.jpg)

</details>

Unity 2022.3 URP captures show contours and wing playback. The wing example uses 4,100 lookup vertices and 37 frames. The Flow and WaveWrite checks cover compilation, import and asset settings. Full visual parity with UE is unverified.

### Profiling · Trace a pixel back to its draw

Start with the [performance map](https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=audit), then search [18 troubleshooting cases](https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=triage) by symptom. Copy a UE console command or follow the Unity checks. Inspect the draw with [RenderDoc](https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=renderdoc) and compare formats, resolution and mip costs in the [budget calculator](https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=budget).

![Symptom search and troubleshooting](docs/showcase/en/triage.jpg)

<details>
<summary>Open the map, capture steps, engine diagnostics and budget calculator</summary>

![Performance map](docs/showcase/en/map.jpg)

![RenderDoc steps](docs/showcase/en/capture.jpg)

![UE commands](docs/showcase/en/commands.jpg)

![Unity checks](docs/showcase/en/unity.jpg)

![Budget calculator](docs/showcase/en/budget.jpg)

</details>

### Import scripts and material instances

1. Review cost and mobile options in the material panel. Expression and sample node counts do not measure GPU instructions.
2. **UE** Place Python beside the supplied PNGs and follow the script header in the editor. It prepares textures, a parent material and an MI. Paste the native graph, bind the named textures, connect outputs and save. Assign the MI to the mesh and enable overrides in the instance editor.
3. **Unity** Put the C# script in its specified Editor folder, supply the textures and run Setup under Tools → N-DOT. Connect HLSL or Shader Graph next. Water uses two alternating RG32F targets. Initialize and reset both RG channels to 0.5.

<details>
<summary>View costs and both script downloads</summary>

![Cost and mobile options](docs/showcase/en/cost.jpg)

![Engine setup scripts](docs/showcase/en/setup.jpg)

</details>

## Offline use and test scope

Open the [studio](https://ndot.zhuoyulabs.com/?lang=en) online and let it cache before reopening offline. If you have the standalone edition, open index.html directly in Chrome without a server. WebGL 2 and floating-point render target support depend on the device. This repository contains the showcase and captures.

The UE 5.8.4 import checks covered Valley, Flow and WaveWrite. In an earlier valley test on one Adreno 750 device at 3200 × 1440, median GPU time was 12.68 ms in the base scene and 14.36 ms with ink wash and a 2 px outline. These measurements apply to that scene.

[LookDev](https://ndot.zhuoyulabs.com/?lang=en&page=studio) · [Prompt workbench](https://ndot.zhuoyulabs.com/?lang=en&page=prompts&tab=workbench) · [Zhuoyu Labs](https://work.zhuoyulabs.com/) · [GitHub](https://github.com/Elviszhuoyu) · [Sphere icon by Gravity UI](https://github.com/gravity-ui/icons/blob/main/LICENSE)
