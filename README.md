<div align="center">

**English**　|　[简体中文](README_CN.md)

<br /><br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showcase/brand-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/showcase/brand-light.svg" />
  <img alt="N·DOT" src="docs/showcase/brand-light.svg" height="46" />
</picture>

<br /><br />

**Zero-Install Real-Time Shader Lab, Native UE5 Material Graph Builder & Dual-Engine TA Toolkit**

Prototype shaders and data maps in the browser, then bring **0-Custom native graphs, matched textures, and auto-import scripts** straight into your engine.

[Launch Studio](https://ndot.zhuoyulabs.com/?lang=en)　·　[RT Water Wave](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=pipelines&id=wave)　·　[Four Seasons Valley](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=landscape-ppv&id=valley)　·　[Face SDF v2](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=anime-face-sdf)　·　[Texture Workshop](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=textures&id=pack)　·　[18-Case Triage](https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=triage)

<br />

<img src="docs/showcase/en/water.webp" alt="Live WebGL water strokes on the left vs UE 5.8.4 Play In Editor on the right" width="100%" />

<sub><b>Featured Capture · Ping-Pong RT Water Wave</b>: Live WebGL strokes on the left vs. UE 5.8.4 Play In Editor on the right (36 captured frames each with matched trajectories). Refraction, caustics, and specular highlights respond in real time as ripples interfere and decay.</sub>

</div>

---

## 1. What is N·DOT?

**N·DOT** ([`ndot.zhuoyulabs.com`](https://ndot.zhuoyulabs.com/?lang=en)) is a **zero-install, offline-ready** browser workbench built for game Technical Artists (TAs). Instead of stopping at pretty WebGL demos, N·DOT closes the production loop from **interactive browser prototyping → matched data texture authoring → 0-Custom UE native node clipboard export → UE Python / Unity C# import scripts → Material Instance (MI) live tuning**:

- **Maintainable Native Graphs, Zero Custom Black Boxes**: Every native UE graph uses **0 Custom nodes, 0 external custom Material Function dependencies, and 0 hardcoded MPC references**, grouped cleanly from inputs to outputs. A separate HLSL tab remains available for shader programmers.
- **Honest A / B / C Delivery Tiers**: All 62 recipes declare their exact delivery tier (**A · Pure-node copy-paste**, **B · Matched companion textures**, **C · Multi-pass system kit**) and real verification state. **11 benchmark subjects across Batch 1 & Batch 2** are compile-tested and side-by-side verified in **UE 5.8.4**.
- **Everyday Offline TA Utilities**: Built-in FlowMap painter & vortex preview, terrain contour generator, Flipbook baker, lossless RGBA channel packer/unpacker (ORM / MaskMap), Ramp LUT builder, Offset 50% / 3×3 seamless tile inspector, Soft VAT baker, 18-case rendering triage tree, and hardware budget calculators.

### Five Workspaces at a Glance

| Workspace | Core Capabilities | Production Problem Solved | Direct Link |
| :--- | :--- | :--- | :--- |
| **01 · LookDev Studio** | Three.js + Studio HDRI material stage, A/B side-by-side lighting comparison, PBR metal/dielectric swatch reference | Calibrate base reflectance, roughness, and exposure quickly | [Open Studio](https://ndot.zhuoyulabs.com/?lang=en&page=studio) |
| **02 · Shader Vault** | 62 recipes (A/B/C tiered), 50-node dictionary, HLSL handbook, RT pipelines, Soft VAT baker, landscape & post-process kits | Tune effects visually and paste clean 0-Custom graphs into UE | [Open Vault](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes) |
| **03 · Math & Textures** | Optical curves, shader math, auto/painted FlowMap, contours, Flipbook, RGBA pack/unpack, Ramp LUT, 3×3 seam check | Generate engine-ready data textures and inspect tiling offline without opening a DCC | [Open Workshop](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=textures) |
| **04 · Profiling & Triage** | UE/Unity audit map, 18-case symptom triage tree, RenderDoc capture guide, G-Buffer reference, budget calculators, CVars | Isolate TSR jitter, sRGB washout, RVT feedback loops, or RT drift in 30 seconds | [Open Profiling](https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=triage) |
| **05 · Prompts & Offline** | TA prompt workbench + PWA offline caching & standalone 5 MB single-file HTML edition | Run in air-gapped studio networks or offline environments directly in Chrome | [Open Prompts](https://ndot.zhuoyulabs.com/?lang=en&page=prompts&tab=workbench) |

### 11 UE 5.8.4 Verified Benchmarks (Batch 1 + Batch 2)

| Delivery Tier | Verified Subjects | Native Graph & Delivery Scope |
| :---: | :--- | :--- |
| **A · Pure-Node Ready** | `UI Health & Delay Trail`, `Hex Energy Shield`, `Segmented Cooldown Ring`, `Bayer Dither Fade` | 47–90 native expressions · 0 Custom · Paste & wire outputs directly |
| **B · Companion Asset Kit** | `Ink Wash & Dry Brush`, `Burn Dissolve`, `Dual-Phase Painted FlowMap`, `Anime Face SDF v2` | 52–84 native expressions · 0 Custom · Matched PNGs / OBJ + import scripts |
| **C · Multi-Pass System** | `Four Seasons Valley (73-node terrain + lake/pine/rock/tower/post)`, `Terrain Pulse Scan (3 sheets)`, `RT Water Wave (Dual RG32F)` | Split material sheets + Material Instance (MI) tuning guide + Blueprint flow |

---

## 2. Side-by-Side Verification: WebGL Preview vs. UE 5.8.4 Native Graphs

### 1. Four Seasons Valley · Layered Terrain, Painted Puddles, RVT Rock Blending & Ink Post

Switch between rain and winter presets in the [Four Seasons Valley](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=landscape-ppv&id=valley), inspect shoreline wetness and snow elevation, then enable [Ink Wash Post-Process](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=landscape-ppv&id=wash). Browser WebGL is on the left and native UE 5.8.4 Default Lit materials are on the right—the main terrain runs in **73 native expressions (0 Custom)** with separate sheets for lake, pines, rocks, tower, and post-process.

![After rain, deep winter and ink wash in WebGL and UE](docs/showcase/en/seasons.jpg)

In UE Landscape Paint mode, brush `Wetland` for pooled water or `Drainage` to clear puddles, and tune `Wetness` / `SnowM` via `MI_Rain_Valley`. Rocks sample ground data through a Runtime Virtual Texture (RVT) for seamless base contact blending.

![UE paint weights, RVT contact and a rock close-up in both renderers](docs/showcase/en/layers.jpg)

---

### 2. Terrain Pulse Scan · Three-Sheet Split (Ground / Beacon / Before-DOF Outline)

[Terrain Pulse Scan](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=fx-survey) splits the system cleanly into **Ground Scan (110 nodes), Beacon Surface (69 nodes), and Constant-Width Outline Post-Process (104 nodes)**. The beacon renders its UV surface textures in BasePass while the post-process runs **Before DOF** using `Custom Stencil 87` and `Custom Depth` to eliminate TSR outline jitter.

![Browser scan and near and far UE captures](docs/showcase/en/scan.jpg)

![Terrain, beacons, outlines and the graph canvas](docs/showcase/en/passes.jpg)

---

### 3. Anime Face SDF v2 · Sculpted Bust, 4 Style Presets & 2D EDT Multi-Frame Fuser

Open [Anime Face SDF](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=anime-face-sdf) to orbit a bare sculpted anime bust with mirrored ears and seamless neck proportions (optional closed-lid line art and bangs shadow toggles). The top row shows the browser bust across front and profile angles; the bottom row verifies the exported head shell in UE 5.8.4 with **65 native expressions**.

![Web profiles and front view above, UE lighting and rotation below](docs/showcase/en/sculpt.jpg)

The exact same live SDF threshold field drives four stylized lighting directions—**Clear Cel, Industrial, Retro Painterly, and UE Neutral Clay**—illustrating how terminator tinting, rim lighting, and ramp palettes shape different art directions from one map:

![Clear cel, industrial, painterly and clay previews](docs/showcase/en/looks.jpg)

Below the viewport sits an industry-standard **Multi-Frame 2D EDT Shadow Fuser**: load 2–9 ordered B&W shadow masks (`0° → 180°`) or try the built-in 6-frame demo (or bake 9 angles from real mesh normals on an uploaded OBJ), preview live on the 3D head, and export either a **single-channel SDF LightMap PNG** or N·DOT's **16-bit dual-side RGBA8 Field PNG**:

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/face.jpg" alt="Face SDF controls and style presets" width="100%" />
      <p align="center"><sub><b>Interactive Relighting & Form Tuning</b>: Azimuth, elevation, feather, and nose/cheek/jaw weights</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/fusion.jpg" alt="Six shadow masks, 2D EDT fusion result and PNG exports" width="100%" />
      <p align="center"><sub><b>Multi-Frame 2D EDT Fusion</b>: Interpolates zero-crossings between masks and exports both PNG formats</sub></p>
    </td>
  </tr>
</table>

---

### 4. High-Frequency Shader Benchmarks (Shield / Cooldown / Dissolve / FlowMap)

Browser WebGL above, native UE 5.8.4 captures below: [Hex Energy Shield](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=hex-energy-shield) (per-cell fracture & recovery), [Cooldown Ring](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=fx-gauge) (derivative-safe 12 o'clock seam + UMG TextBlock digits), [Burn Dissolve](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=recipes&id=noise-dissolve) (two-sided Masked 0.5 clip + ember glow), and **Dual-Phase FlowMap** (`BaseTex` sRGB on, vector maps linear with neutral 128).

![Shield, cooldown, burn dissolve and dual-phase flow](docs/showcase/en/effects.jpg)

---

## 3. Texture Authoring, Flow Painting & Animation Baking

### 1. Automatic Vortex, Painted FlowMap & Terrain Contours

Launch the [Automatic Vortex FlowMap](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=noise-lab&id=eddy&channel=flow&motion=1) with live cyan direction arrows, switch to [Paint Mode](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=noise-lab&id=eddy&channel=flow&brush=1&motion=0) to brush custom currents and export lossless RG PNGs, or open [Terrain Contours](https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=noise-lab&id=contours) for height masks and elevation bands.

![Automatic vortex and flow arrows](docs/showcase/en/flow.jpg)

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/paint.jpg" alt="Painted FlowMap vector field" width="100%" />
      <p align="center"><sub><b>Hand-Painted FlowMap</b>: Brush currents live and export lossless neutral-128 RG PNGs</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/contours.jpg" alt="Terrain contour generator" width="100%" />
      <p align="center"><sub><b>Terrain Contours</b>: Procedural or hand-sculpted ridges with height and normal export</sub></p>
    </td>
  </tr>
</table>

---

### 2. Four Offline Texture Utilities (100% Local In-Browser)

Built for fast daily TA tasks with zero uploads, non-premultiplied RGBA export, and exact engine presets:

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/flipbook.jpg" alt="Flipbook sequence baker" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=textures&id=flipbook">Flipbook Baker</a></b>: Pack animated GIFs or 2–64 PNG frames with ready-to-copy UE SubUV / Unity grid values</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/pack.jpg" alt="RGBA channel packer and unpacker" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=textures&id=pack">RGBA Pack & Unpack</a></b>: UE ORM, Unity MaskMap, custom 4-channel straight RGBA, 1−x invert & channel splitting</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/ramp.jpg" alt="Gradient Ramp and LUT builder" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=textures&id=ramp">Ramp / LUT Builder</a></b>: Toon, Skin SSS, Dissolve presets with linear, smoothstep, and stepped PNG export</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/tile.jpg" alt="Seamless Offset 50% and 3x3 macro tiling check" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=en&page=optics&tab=textures&id=seamless">Seamless & 3×3 Inspector</a></b>: Offset 50% cross-seam check plus high-contrast 3×3 macro repetition spotting</sub></p>
    </td>
  </tr>
</table>

---

### 3. Soft VAT Animation & Unity 2022.3 URP Captures

In the [VAT Lab](https://ndot.zhuoyulabs.com/?lang=en&page=shaders&tab=vat), bake fixed-topology vertex animation (including a 4,100-vertex, 37-frame wing sample) into a reference mesh, 16-bit high/low position PNG, normal map, and decoding metadata. Scope is stated transparently: **designed for fixed-topology vertex animation; changing topology and rigid fracture require separate pipelines**. Below are Unity 2022.3 URP contour & wing VAT playback captures alongside the browser baker:

![Contour rendering and wing VAT in Unity URP](docs/showcase/en/urp.jpg)

![Soft VAT preview](docs/showcase/en/vat.jpg)

---

## 4. Profiling, 18-Case Triage Tree & Dual-Engine Auto-Import

### 1. Performance Audit, Symptom Triage, RenderDoc & Budget Calculators

Diagnose defects and bottlenecks rapidly across the [Performance Audit Map](https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=audit) and [18-Case Triage Tree](https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=triage) (covering TSR outline jitter, RG16F drift, sRGB mismatches, FlowMap compression drift, polar Atan2 seams, CustomDepth UV limits, RVT feedback loops, VSM WPO invalidation, mobile Masked overdraw, and FP16 precision), paired with RenderDoc workflows, UE console commands, Unity checks, and a 4-in-1 VRAM / texel density / frame-time / LOD calculator:

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/triage.jpg" alt="Searchable 18-case rendering triage tree" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=triage">18-Case Triage Tree</a></b>: Search by visual defect or CVar for 30-second checks, root causes, and fixes</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/map.jpg" alt="Performance audit workflow map" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=audit">Performance Audit Map</a></b>: Structured profiling paths across Frame, CPU, GPU, Draw Calls, and Shaders</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/capture.jpg" alt="RenderDoc frame capture guide" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=renderdoc">RenderDoc Capture Flow</a></b>: Trace broken pixels back to Draw Calls, Pixel History, and UE shader symbols</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/budget.jpg" alt="VRAM, texel density, frame time and LOD calculators" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=budget">4-in-1 Budget Calculators</a></b>: Texture VRAM by format/mips, texel density, frame-time splits, and LOD chains</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/commands.jpg" alt="UE console diagnostic commands" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=en&page=profiling&tab=tools">UE Console Commands</a></b>: Filtered by Perf, Lumen, Debug, and RenderDoc with one-click copy</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/unity.jpg" alt="Unity URP diagnostic workflow" width="100%" />
      <p align="center"><sub><b>Unity / URP Checks</b>: Frame Debugger, Profiler, and G-Buffer verification steps</sub></p>
    </td>
  </tr>
</table>

---

### 2. Cost Ledger, Mobile Fallback & UE Python / Unity C# Import Scripts

Every native material page embeds a **Cost & Mobile Fallback** breakdown (live expression/sampler counts, pipeline overdraw tags, and desktop vs. mobile trade-offs) plus zero-dependency **UE Python (`.py`)** and **Unity C# (`.cs`)** auto-import scripts:

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/cost.jpg" alt="Cost ledger and mobile fallback recommendations" width="100%" />
      <p align="center"><sub><b>Cost Ledger & Mobile Fallback</b>: Live graph counts, VRAM footprint, and mobile fallback savings</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/en/setup.jpg" alt="UE Python and Unity C# auto-import scripts" width="100%" />
      <p align="center"><sub><b>Dual-Engine Import Scripts</b>: Automates texture sRGB/compression/mips, RTs, master materials, and MIs</sub></p>
    </td>
  </tr>
</table>

**Three-Step Engine Setup:**
1. **Check Material Details & Cost**: Review domain, blend mode, shading model, and mobile notes (graph expression/sample counts are structural stats and do not replace target-GPU instruction profiling).
2. **Unreal Engine 5**: Place the `.py` script beside the downloaded PNGs and run it in the UE editor to configure texture sRGB/compression/mip/address flags, create the master material with Details configured plus a Material Instance (`MI_*`), and open the Material Editor. Press `Ctrl+V` to paste the native graph, bind named textures, wire outputs, save, and tune live on the MI.
3. **Unity URP**: Drop the `.cs` script into an `Editor` folder, import the PNGs, and run `Tools → N-DOT → Setup` to configure `TextureImporter`, `RGFloat` ping-pong RenderTextures, and URP materials before wiring HLSL or Shader Graph.

---

## 5. Offline Usage, Verification Scope & Attribution

- **Offline Operation**: Visit [`ndot.zhuoyulabs.com`](https://ndot.zhuoyulabs.com/?lang=en) once online to warm the PWA cache, or open the standalone single-file `index.html` directly in Chrome with no local server required (WebGL 2 and floating-point RT support vary by GPU/driver).
- **Verified Scope & Boundaries**:
  - **UE 5.8.4**: All 11 benchmark subjects (20 native graphs) compiled cleanly in fresh projects with 0 Custom nodes, 0 external custom MFs, and 0 MPCs; 10 example levels reopened with 0 Map Check errors/warnings; `Valley`, `Flow`, and `WaveWrite` Python import scripts verified end-to-end.
  - **Unity 2022.3.62f3 URP**: Contour and wing VAT rendering verified in-editor; `Flow` and `WaveWrite` C# import scripts compiled and verified for texture/RT asset settings; full visual parity across all other recipes in Unity is not yet verified.
  - **Mobile Reference Point**: On one Adreno 750 device at `3200 × 1440`, the Four Seasons Valley scene measured `12.68 ms` median GPU frame time in the base pass and `14.36 ms` with ink wash and a 2 px outline (specific to that test scene and device).
  - This repository hosts the public bilingual showcase and verified captures.

---

<div align="center">

[Launch Studio](https://ndot.zhuoyulabs.com/?lang=en) · [LookDev](https://ndot.zhuoyulabs.com/?lang=en&page=studio) · [Prompt Workbench](https://ndot.zhuoyulabs.com/?lang=en&page=prompts&tab=workbench) · [Zhuoyu Labs Portfolio](https://work.zhuoyulabs.com/) · [GitHub](https://github.com/Elviszhuoyu) · [Sphere Icon License](https://github.com/gravity-ui/icons/blob/main/LICENSE)

<sub>© Zhuoyu Labs · Elviszhuoyu</sub>

</div>
