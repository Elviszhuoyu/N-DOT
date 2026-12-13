[English](README.md) | **简体中文**

# N·DOT

[![Live Studio](docs/showcase/live-studio.svg)](https://ndot.zhuoyulabs.com/?lang=zh)

先在浏览器里把效果调顺眼，再把能拆开、能改参数的材质节点带回虚幻引擎。

[打开工作台](https://ndot.zhuoyulabs.com/?lang=zh) · [试试地形脉冲](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=fx-survey) · [画一张流向图](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=noise-lab&id=eddy&brush=1&channel=flow&motion=0)

用支持 WebGL 2 的浏览器就能开始。便携版只有一个 HTML，断网也能用。这个公开仓库收录使用说明和实拍图，不包含源码和离线包。

<p>
  <img width="74%" src="docs/showcase/studio.png" alt="桌面端的虹彩环结与六个直达实验">
  <img width="22.8%" src="docs/showcase/studio-mobile.png" alt="手机端暗色主场与五个悬浮按钮">
</p>

## 62 套实时着色器，拆开看每一步怎么算

拿[血量延迟扣减](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=fx-damage)试试。拖低剩余血量，看橙色斜纹什么时候追上绿色的主条。展开「引擎接入」，复制 UE 原生节点，在材质编辑器空白处按 Ctrl+V。材质域选 User Interface，颜色输出接 Final Color。

| WebGL · 网页预览 | UE 5.6.1 · 原生材质实际渲染 |
|:--:|:--:|
| ![网页血量条与斜纹延迟区](docs/showcase/web-health-54.png) | ![UE 原生图编译后的渲染目标实拍](docs/showcase/ue56-health-54.png) |

<!-- 可选补图位，保存为 docs/showcase/ue56-material-editor.png。使用下方同一组参数，保留材质编辑器节点与预览，遮去工程路径。 -->

两边都是受击刚发生的一刻，剩余 54%，刚损失 32 个百分点。可以对照绿条末端和橙色斜纹的宽度。右图来自 UE 编译后实际绘制的渲染目标。网页额外画了数字和刻度，在 UE 里这部分交给 UMG。

想看接线和计算过程，选 **105 组原生材质图**。想直接改 HLSL，选 **119 组已接好输入的 Custom 节点组**。两组统计都计入配方变体和其他工具。粘贴后，按每个示例的说明选择材质域、挂贴图、连接主输出。

也可以试试 [Pre-Z 双层半透](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=prez-layered-translucency)和[地形脉冲扫描](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=fx-survey)。扫描请放到有高差的地面上，平面看不到等高线的变化。地表、信标和等宽描边要分别接入。

<details>
<summary>UE 5.6.1 实拍 · 同一次扫描怎样依次显出四个信标</summary>

这块测试地形只保留了脉冲和描边。地面和四根独立的信标使用同一个扫描原点与半径。把半径往外推，先出现两根信标，再看到全部四根。

| 0.52 m | 1.62 m | 2.38 m |
|:--:|:--:|:--:|
| ![0](docs/showcase/ue56-ridge-52.png) | ![2](docs/showcase/ue56-ridge-162.png) | ![4](docs/showcase/ue56-ridge-238.png) |

</details>

## 在浏览器里烘焙动画和面部阴影

- [GLB → VAT](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=vat)　先播放绸缎示例，再导入带动画的 GLB，选择帧率后烘焙。一起导出网格、位移图和动态法线图，进引擎时保留查表用的 UV。
- [OBJ → 面部 SDF](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=anime-face-sdf)　导入展开过 UV 的脸模，转动光源检查明暗交界。可以导出当前角度的 SDF、16 个方向的图集，或用于连续转光的双向阈值图。

![VAT 动画回放、采样率与贴图尺寸](docs/showcase/vat-baker.png)

## 20 类纹理，5 个输出通道

[顺着水流的方向画几笔](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=noise-lab&id=eddy&brush=1&channel=flow&motion=0)，点「流动预览」。换一种纹理，比较同一条笔迹怎样改变表面。做图形遮罩时，可以从[地形等高线](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=noise-lab&id=contours)开始。高度、法线、曲率、AO 和 Flow Map 都能单独导出 PNG。

![在画布上用四笔绘制的旋涡流向图](docs/showcase/flow-map.png)

## 从脚边的压草痕迹，到四季山谷

[在草地上拖一下](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=pipelines&id=accumulate)，观察鼠标离开后，渲染目标怎样保留经过的痕迹。再换成雪地和胎印，比较回弹和消退速度。进入[四季山谷](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=landscape-ppv&id=valley)，把雨后切换成深冬，再打开[水墨后期](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=landscape-ppv&id=wash)，转动镜头观察笔触如何跟着山体走。

![三维山谷中的水墨留白与塔楼](docs/showcase/ink-valley.png)

## 同一盏灯下，比一比两套材质

[打开 A/B 审图台](https://ndot.zhuoyulabs.com/?lang=zh&page=studio&tab=compare)，导入本地 GLB 或 OBJ，载入 HDR 环境。固定灯光后，换贴图或调粗糙度，高光的变化更容易判断。复制实验链接不会带走你的本地文件。

## 查到出错的那次绘制，算清资源预算

[RenderDoc 与 UE 5.5 抓帧笔记](https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=renderdoc)整理了抓帧时容易踩的坑。[四个计算器](https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=budget&id=memory)分别估算纹理显存、纹素密度、帧时间和 LOD。出差或内网审图时，可以直接打开便携 HTML，脚本、字体和棚拍环境随文件一起走。

## 五分钟找对工具

| 工作区 | 适合谁 | 第一个实验 |
|---|---|---|
| [01 光学主场](https://ndot.zhuoyulabs.com/?lang=zh&page=studio&tab=compare) | 材质与灯光美术 | 在同一模型上对比两套表面 |
| [02 着色器库](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=prez-layered-translucency) | 材质美术、技术美术 | 看深度预写，复制节点 |
| [03 数学与噪波](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=noise-lab&id=eddy&brush=1&channel=flow&motion=0) | 贴图与特效美术 | 手绘流向并导出贴图 |
| [04 性能与管线](https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=renderdoc) | 渲染与性能优化人员 | 从异常像素回查绘制事件 |
| [05 指令工坊](https://ndot.zhuoyulabs.com/?lang=zh&page=prompts&tab=workbench) | 需要整理技术需求的同事 | 把项目约束拼进指令 |

顶栏 **?** 可以按任务找入口，**Ctrl+K** 可直接搜索。切换到英文后，实战指令正文和部分抓帧长笔记保留中文，并标明原文语言。

## 实际验证到了哪一步

- **UE 5.6.1**　Windows D3D11 / SM5 下分两轮验证了 105 组原生图和 119 组 Custom。导入、接输出、按需绑定测试纹理，编译后保存并重开。网页用 WebGL 展示原理，最终画面还会受灯光、模型 UV、贴图和后期影响。
- **安卓 Vulkan**　一台 Adreno 750 手机运行 UE 5.8.4 山谷场景。3200 × 1440、2,698 株树，原图 GPU 耗时中位数为 12.68 ms，加水墨与 2 px 信标描边后为 14.36 ms。每档记录 1,020 帧，舍弃前 300 帧。数据仅代表这套 UE 测试场景。
- **离线版**　在 Chrome 断网环境打开单个 HTML 并进入各工作区，运行无需外部 CDN。
- **Unity**　URP 示例供接入参考，部分 HLSL 片段通过 DXC 静态检查，编辑器与设备端尚待验证。

[联系作者](https://work.zhuoyulabs.com/) · [个人 GitHub](https://github.com/Elviszhuoyu) · [球形图标来自 Gravity UI](https://github.com/gravity-ui/icons/blob/main/LICENSE)
