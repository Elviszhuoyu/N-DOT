<div align="center">

**简体中文**　|　[English](README.md)

<br /><br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showcase/brand-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/showcase/brand-light.svg" />
  <img alt="N·DOT" src="docs/showcase/brand-light.svg" height="46" />
</picture>

<br /><br />

**面向游戏技术美术（TA）的实时着色器实验室、UE 5 原生节点工坊与双引擎管线工具箱**

用浏览器实时试调材质与贴图，带着 **0 Custom 原生节点、同源数据图与自动导入脚本** 直接进引擎。

[在线打开工作台](https://ndot.zhuoyulabs.com/?lang=zh)　·　[RT 交互水面](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=pipelines&id=wave)　·　[四季山谷](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=landscape-ppv&id=valley)　·　[面部 SDF](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=anime-face-sdf)　·　[贴图工坊](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=textures&id=pack)　·　[18 条故障诊断](https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=triage)

<br />

<img src="docs/showcase/zh/water.webp" alt="左侧为网页实时划水，右侧为 UE 5.8.4 Play 模式的水波响应" width="100%" />

<sub><b>首图实录 · RT 双帧交互水面</b>：左侧 WebGL 实时划水，右侧 UE 5.8.4 Play 模式实拍（各 36 帧同轨迹对比）。水底折射、焦散与高光随波动方程实时干涉并自然衰减。</sub>

</div>

---

## 一、N·DOT 是什么？

**N·DOT**（[`ndot.zhuoyulabs.com`](https://ndot.zhuoyulabs.com/?lang=zh)）是一套**零安装、支持离线运行**的浏览器端技术美术（TA）可视化工作台。它不是只能看不能用的 WebGL 效果画廊，而是打通了 **「浏览器实时调参 → 同源数据贴图生成 → 0 Custom UE 原生节点复制 → UE Python / Unity C# 自动导入脚本 → 材质实例（MI）实时调参」** 的完整生产链路：

- **可维护原生节点，拒绝黑盒 Custom**：原生节点页全程 **0 个 Custom 表达式、0 外部自定义材质函数依赖、0 硬引用 MPC**，按「坐标与参数 → 运算 → 输出」语义分组排布；HLSL 页另行保留给程序与进阶 TA。
- **三端同源、诚实分级**：全站 62 套着色配方统一标明 **A（纯节点复制即用）/ B（配套同源资产即用）/ C（多材质系统套件）** 交付等级与真实核验状态，其中 **11 项核心标杆已在 UE 5.8.4 完成粘贴编译、调参与实机截图对照**。
- **开箱即用的日常 TA 实用工具**：内置 FlowMap 手绘与涡流、地形等高线、Flipbook 序列合成、RGBA 通道打包/拆包、Ramp LUT、四方连续 3×3 质检、Soft VAT 烘焙、18 条可检索故障诊断树与双引擎预算计算器。

### 五大工作区一览

| 工作区 | 核心功能 | 解决什么实际问题 | 直达入口 |
| :--- | :--- | :--- | :--- |
| **01 · 材质工作台** | Three.js + HDRI LookDev 看球、双球 A/B 同光对比、PBR 常见材质色值速查 | 快速校准基础物理反光、粗糙度与曝光参考 | [进入工作台](https://ndot.zhuoyulabs.com/?lang=zh&page=studio) |
| **02 · 着色器库** | 62 套配方（A/B/C 分级）、50 个节点字典、HLSL 宝典、RT 交互、Soft VAT、地形与后期 | 浏览器所见即所得调参，复制 0 Custom 原生节点直达 UE | [进入着色器库](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes) |
| **03 · 数学与贴图工坊** | 光学曲线、图形数学、FlowMap 自动/手绘、等高线、Flipbook、RGBA 打包/拆包、Ramp、接缝 3×3 质检 | 无需启动 DCC 即可离线生产引擎数据图、查通道与排查平铺花斑 | [进入贴图工坊](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=textures) |
| **04 · 性能与管线** | UE/Unity 性能审核地图、18 条症状故障诊断树、RenderDoc 抓帧指南、G-Buffer 速查、预算计算器、控制台命令 | 遇到 TSR 抖动、sRGB 发白、RVT 黑屏、RT 漂移时 30 秒查定位与修法 | [进入性能与管线](https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=triage) |
| **05 · 提示词与离线便携** | TA 提示词工作台、PWA 断网缓存与 5 MB 单文件便携版 HTML | 保密项目、内网或断网环境打开浏览器直接工作 | [进入提示词台](https://ndot.zhuoyulabs.com/?lang=zh&page=prompts&tab=workbench) |

### UE 5.8.4 已实机核验的 11 项标杆（Batch 1 + Batch 2）

| 交付等级 | 已核验专题 | 交付形式与关键指标 |
| :---: | :--- | :--- |
| **A · 纯节点即用** | `UI 血量与延迟扣减`、`六边形能量护盾`、`UI 冷却分段环`、`Bayer 抖动渐隐` | 47–90 原生表达式 · 0 Custom · 粘贴连主输出即可复现 |
| **B · 配套资产即用** | `水墨破墨与飞白`、`噪波灼烧溶解`、`手绘 FlowMap 双相流动`、`卡通面部 SDF v2` | 52–84 原生表达式 · 0 Custom · 随包提供同源 PNG / OBJ 与自动导入脚本 |
| **C · 多材质系统套件** | `四季山谷（主地形 73 节点 + 湖/松/岩/塔/后期）`、`地形脉冲扫描（三页拆分）`、`RT 交互水面（双缓冲 RG32F）` | 分页材质画布 + 材质实例（MI）调参指引 + 蓝图交互规范 |

---

## 二、核心实机对照：WebGL 预览 vs UE 5.8.4 原生材质

### 1. 四季山谷 · 复层地貌、手绘积水、RVT 石根与水墨后期

在 [四季山谷](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=landscape-ppv&id=valley) 切换雨后与深冬气候，观察泥滩、草地、岩壁、积水与雪线联动，再叠加 [水墨后期](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=landscape-ppv&id=wash)。左列为浏览器实时预览，右列为 UE 5.8.4 原生材质实拍——主地形走 Default Lit，**仅 73 个原生表达式（0 Custom）**，配套湖面、松树、岩石、塔楼与后期独立分页交付。

![雨后、深冬和水墨后期的网页及 UE 同机位实拍](docs/showcase/zh/seasons.jpg)

在 UE Landscape 绘制模式中可直接用 `Wetland` 加湿、`Drainage` 局部排水，通过材质实例 `MI_Rain_Valley` 调节 `Wetness` 与 `SnowM`；岩石通过运行时虚拟纹理（RVT）采样脚下地表完成石根过渡。

![UE 地形绘制与 RVT，网页及 UE 的近景岩石](docs/showcase/zh/layers.jpg)

---

### 2. 地形脉冲扫描 · 三材质页拆分（地表 / 信标 / Before DOF 描边）

[地形脉冲扫描](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=fx-survey) 将复杂扫描系统清晰拆分为**地表扫描（110 节点）、信标本体（69 节点）、等宽外描边后期（104 节点）**三张原生画布。信标表面纹理与发光在自身 BasePass 阶段用模型 UV 着色，后处理阶段仅借 `Custom Stencil 87` 与 `Custom Depth` 在 **Before DOF** 完成无 TSR 抖动的四向等宽外描边。

![网页地形扫描与 UE 近场、远场描边](docs/showcase/zh/scan.jpg)

![地表、信标、等宽描边与节点画布](docs/showcase/zh/passes.jpg)

---

### 3. 卡通面部 SDF v2 · 雕塑素模、四套风格与 2D EDT 多帧阴影融合

打开 [卡通面部 SDF 阴影](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=anime-face-sdf) 可旋转检视完整镜像双耳与无缝脖颈的二次元雕塑半身像，默认纯净素面（避免平面眼睛在侧视角拉伸失真），可按需开启闭眼线稿与刘海投影。上排为浏览器多角度预览，下排为 UE 5.8.4 导入同源头壳 OBJ 与 **65 个原生表达式**的实机转光验证。

![上排为网页左右侧面与正面，下排为 UE 双侧光和转头实拍](docs/showcase/zh/sculpt.jpg)

同一份实时 SDF 阈值场可一键切换 **清透赛璐璐、冷峻工业、复古厚涂、素模对照** 四种着色风格，直观看清同一套 SDF 阴影边界在不同风格化管线下的明暗交界与色彩表现：

![清透赛璐璐、冷峻工业、复古厚涂、素模对照](docs/showcase/zh/looks.jpg)

底部内置与大厂二次元角色管线同源的 **「多帧阴影 2D EDT 融合工坊」**（支持导入 2–9 张 `0° → 180°` 黑白阴影蒙版或一键体验内置 6 帧示例，亦支持对导入的自有 OBJ 按真实网格法线执行 9 向融合），可直接推入 3D 头模实时转光预览，并同时导出**标准单通道 SDF PNG** 与 **RGBA8 16-bit 双向阈值图 PNG**：

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/face.jpg" alt="面部 SDF 实时控制与风格区" width="100%" />
      <p align="center"><sub><b>实时转光与形态精修</b>：调节方位角、仰角、羽化及鼻梁/颧骨/下颌受光权重</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/fusion.jpg" alt="六帧蒙版、2D EDT 融合结果和 PNG 输出" width="100%" />
      <p align="center"><sub><b>多帧 2D EDT 阴影融合</b>：相邻蒙版零等值线插值，导出单通道或 16-bit 双向阈值图</sub></p>
    </td>
  </tr>
</table>

---

### 4. 高频实战材质对照（护盾 / 冷却环 / 灼烧溶解 / FlowMap）

上排为浏览器实时预览，下排为 UE 5.8.4 原生节点同参实拍：[六边形护盾](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=hex-energy-shield)（逐格击碎恢复）、[分段冷却环](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=fx-gauge)（极坐标防 12 点接缝黑线 + UMG TextBlock 数字）、[噪波灼烧溶解](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=noise-dissolve)（双面 Masked 0.5 裁切 + 余热发光）与 **FlowMap 双相流动**（BaseTex 开 sRGB，三张矢量图关 sRGB 守住 128 中性零点）。

![六边形护盾、冷却环、灼烧溶解、FlowMap 双相流动](docs/showcase/zh/effects.jpg)

---

## 三、贴图生产、手绘流向与动画烘焙工坊

### 1. 自动涡流、手绘 FlowMap 与地形等高线

进入 [自动涡流 FlowMap](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=noise-lab&id=eddy&channel=flow&motion=1) 实时观察青色矢量箭头与流动方向；切到 [手绘流向](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=noise-lab&id=eddy&channel=flow&brush=1&motion=0) 沿河道涂抹并一键导出无损 RG 流向图；或打开 [地形等高线](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=noise-lab&id=contours) 制作地图线、微凸线与高程遮罩。

![自动涡流与流向箭头](docs/showcase/zh/flow.jpg)

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/paint.jpg" alt="手绘流向向量图" width="100%" />
      <p align="center"><sub><b>手绘 FlowMap 笔刷</b>：实时预览流动轨迹，导出 128 中性值无损 RG PNG</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/contours.jpg" alt="地形等高线生成器" width="100%" />
      <p align="center"><sub><b>地形等高线生成器</b>：支持程序地形与手绘山脊，导出高程底图与法线</sub></p>
    </td>
  </tr>
</table>

---

### 2. 四大离线贴图实用工具（全部浏览器本地完成）

覆盖一线 TA 最高频的贴图处理与质检需求，零上传、零外链、非预乘无损 PNG 导出：

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/flipbook.jpg" alt="序列图 Flipbook 合成器" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=textures&id=flipbook">序列图合成 · Flipbook</a></b>：导入 GIF 或 2–64 张 PNG 自动排格，附 UE SubUV / Unity 参数</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/pack.jpg" alt="RGBA 通道打包与拆包" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=textures&id=pack">RGBA 通道打包与拆包</a></b>：UE ORM / Unity MaskMap / 自定义 4 通道、1−x 反转与非预乘导出</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/ramp.jpg" alt="渐变 Ramp / LUT 查找表生成器" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=textures&id=ramp">渐变 Ramp / LUT 生成器</a></b>：卡通三阶、皮肤 SSS、溶解色带预设，线性/柔和/阶梯插值导出</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/tile.jpg" alt="四方连续 Offset 50% 与 3×3 宏观质检" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=textures&id=seamless">四方连续与 3×3 质检</a></b>：Offset 50% 十字查接缝，3×3 高对比度 3 秒揪出平铺明暗花斑</sub></p>
    </td>
  </tr>
</table>

---

### 3. Soft VAT 顶点动画与 Unity 2022.3 URP 实拍

在 [VAT 动画工坊](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=vat) 烘焙固定拓扑蒙皮/形变网格（内置 4,100 顶点、37 帧蝶翼样例），输出基准网格、16-bit 高低字节位移图、法线图与解码参数。适用边界清晰标明：**适用于固定拓扑顶点动画，拓扑变化与刚体破碎需另走专用管线**。下图为 Unity 2022.3 URP 等高线与蝶翼 VAT 实机回放，以及浏览器内烘焙预览界面：

![Unity URP 实测的等高线与蝶翼 VAT](docs/showcase/zh/urp.jpg)

![蝶翼动画烘焙预览](docs/showcase/zh/vat.jpg)

---

## 四、性能排查、故障诊断树与双引擎自动导入

### 1. 性能审核、18 条可检索故障诊断、RenderDoc 与预算工具

遇到画面异常或掉帧时，从 [性能审核地图](https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=audit) 与 [18 条故障诊断树](https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=triage) 反查定位法、根因与修法（涵盖 TSR 描边抖动、RG16F 漂移、sRGB 误设、FlowMap 压缩偏移、Atan2 接缝、CustomDepth 无 UV、RVT 反馈环、VSM WPO 失效、移动端 Masked 与 FP16 等实战坑点），配合 RenderDoc 抓帧流、UE 控制台命令、Unity 诊断指引与贴图/纹素/帧时/LOD 四合一预算计算器形成闭环：

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/triage.jpg" alt="18 条按症状检索的故障诊断树" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=triage">18 条故障诊断树</a></b>：按画面症状/CVar 检索，直给定位法、根因、修法与站内验证入口</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/map.jpg" alt="性能审核排查地图" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=audit">性能审核地图</a></b>：按帧率/CPU/GPU/DrawCall/Shader 五大瓶颈给出真机验证路径</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/capture.jpg" alt="RenderDoc 抓帧排查指南" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=renderdoc">RenderDoc 抓帧流</a></b>：从异常像素倒查 Draw Call、Pixel History 与 UE 符号调试说明</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/budget.jpg" alt="贴图显存、纹素密度、帧时间与 LOD 预算计算器" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=budget">四合一预算计算器</a></b>：精确核算压缩格式显存、纹素密度、帧时间分配与 LOD 递减</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/commands.jpg" alt="UE 控制台诊断指令速查" width="100%" />
      <p align="center"><sub><b><a href="https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=tools">UE 诊断命令速查</a></b>：按性能、Lumen、可视化、抓帧分类，一键复制进控制台</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/unity.jpg" alt="Unity / URP 性能诊断步骤" width="100%" />
      <p align="center"><sub><b>Unity / URP 排查工具</b>：Frame Debugger、Profiler 与 G-Buffer 核对指引</sub></p>
    </td>
  </tr>
</table>

---

### 2. 成本账本、移动端降级与双引擎自动导入脚本

每张原生材质页都内嵌 **「成本与移动端降级」**（实时统计表达式数、采样槽与管线过绘风险，标明桌面/移动端取舍）与 **「自动导入脚本 · UE / Unity」**（零外部依赖，一键下载 `.py` / `.cs`）：

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/cost.jpg" alt="材质成本账本与移动端降级建议" width="100%" />
      <p align="center"><sub><b>成本账本与移动端降级</b>：如实统计结构采样与显存，标注桌面标准档与移动端降级收益</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/showcase/zh/setup.jpg" alt="UE Python 与 Unity C# 自动导入脚本入口" width="100%" />
      <p align="center"><sub><b>双引擎自动导入脚本</b>：自动配好 sRGB / 压缩 / Mip / RT，省去繁琐手工配置</sub></p>
    </td>
  </tr>
</table>

**三步快速落地引擎：**
1. **核对属性与成本**：在材质页确认材质域、混合模式、着色模型与移动端降级建议（注：表达式与采样槽统计不能直接替代目标 GPU 实测指令数）。
2. **Unreal Engine 5**：将下载的 `.py` 与配套 PNG 放入同一目录并在编辑器执行——脚本自动建目录、配好每张贴图的 sRGB/压缩/Mip/寻址、创建母材质 Details 与材质实例（MI）并打开材质编辑器；接着 `Ctrl+V` 粘贴原生节点、指定同名贴图、连主输出并保存，最后双击 MI 勾选参数实时调节。
3. **Unity URP**：将生成的 `.cs` 放入 `Editor` 目录并导入贴图，运行菜单 `Tools → N-DOT → Setup` 自动配置 `TextureImporter`、`RGFloat` 双缓冲 RT 与 URP 材质，再接入 HLSL 或 Shader Graph。

---

## 五、离线使用、实测范围与项目声明

- **离线运行**：联网访问 [`ndot.zhuoyulabs.com`](https://ndot.zhuoyulabs.com/?lang=zh) 完成 PWA 缓存后即可断网重开；持有便携单文件版时，直接用 Chrome 打开 `index.html` 即可运行，无需本地服务（WebGL 2 与浮点 RT 能力取决于设备硬件）。
- **诚实实测边界**：
  - **UE 5.8.4**：11 项标杆（20 张原生图）已在空工程粘贴编译通过（0 Custom、0 外部自定义 MF、0 MPC），10 张示例关卡重开 Map Check 0 错误 0 警告；`Valley`、`Flow`、`WaveWrite` 三份 Python 自动导入脚本已实跑核验。
  - **Unity 2022.3.62f3 URP**：已完成等高线与蝶翼 VAT 实机渲染验证，以及 `Flow`、`WaveWrite` 两份 C# 导入脚本编译执行与资产属性回读；其余效果的完整 Unity 渲染一致性尚未全量验证。
  - **移动端参考基线**：实测记录来自单台 Adreno 750 设备 `3200 × 1440` 四季山谷场景——基础场景 GPU 中位耗时 `12.68 ms`，叠加水墨与 2 px 描边后为 `14.36 ms`（仅作该场景参考，不代表其他设备通用数据）。
  - 本仓库为公开展示与文档仓库，仅存放中英文说明与实拍图集。

---

<div align="center">

[在线工作台](https://ndot.zhuoyulabs.com/?lang=zh) · [材质对照](https://ndot.zhuoyulabs.com/?lang=zh&page=studio) · [提示词工作台](https://ndot.zhuoyulabs.com/?lang=zh&page=prompts&tab=workbench) · [Zhuoyu Labs 作品集](https://work.zhuoyulabs.com/) · [GitHub](https://github.com/Elviszhuoyu) · [图标授权](https://github.com/gravity-ui/icons/blob/main/LICENSE)

<sub>© Zhuoyu Labs · 卓雨 (Elviszhuoyu)</sub>

</div>
