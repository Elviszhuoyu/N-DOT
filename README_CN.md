**简体中文**　|　[English](README.md)

# N·DOT

用浏览器试材质，带着节点和贴图进引擎。

[划一下水面](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=pipelines&id=wave) · [进入四季山谷](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=landscape-ppv&id=valley) · [旋转面部光照](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=anime-face-sdf) · [打开工作台](https://ndot.zhuoyulabs.com/?lang=zh)

![左侧为网页实时划水，右侧为 UE 5.8.4 Play 模式的水波响应](docs/showcase/zh/water.webp)

**留意划过后第二圈波纹。** 左右各 36 帧实录，使用相近的输入轨迹。水底的折射、焦散和高光随着波面一起变化。拖出两道交叉轨迹，松手观察干涉和衰减，再清空重试。

网页提供 62 套配方。下方两批共 11 个案例已在 UE 5.8.4 验证。原生节点页使用 **0 个 Custom**，无外部自定义材质函数依赖。HLSL 页另提供 Custom 路线。

## 从网页到 UE 5.8.4

### 四季山谷 · 一处机位，三种气氛

在[山谷](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=landscape-ppv&id=valley)切换雨后和深冬，沿湖岸看湿地与雪线，再打开[水墨后期](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=landscape-ppv&id=wash)。左列为网页，右列为 UE 原生材质。UE 地形走 Default Lit，主地形 73 个表达式。

![雨后、深冬和水墨后期的网页及 UE 同机位实拍](docs/showcase/zh/seasons.jpg)

<details>
<summary>看地形绘制与 RVT 石根过渡</summary>

在 Landscape 绘制模式用 Wetland 加湿、Drainage 排水。打开地形材质实例，勾选 Wetness 和 SnowM 调整湿度与雪线。岩石通过运行时虚拟纹理读取脚下地表，让底部与泥土衔接。

![UE 地形绘制与 RVT，网页及 UE 的近景岩石](docs/showcase/zh/layers.jpg)

</details>

### 脉冲扫描 · 信标为什么能保留纹理

![网页地形扫描与 UE 近场、远场描边](docs/showcase/zh/scan.jpg)

[地表、信标、描边](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=fx-survey)分成三张材质页，分别为 110、69、104 个表达式。模型用自己的 UV 着色。Custom Stencil 提供 ID，Custom Depth 用于深度判断，后期在 Before DOF 做四向采样描边。调整 Radius 和 Speed 时，把公共参数同时写入相关实例。

<details>
<summary>查看三张材质页入口与原生节点</summary>

![地表、信标、等宽描边与节点画布](docs/showcase/zh/passes.jpg)

</details>

### 卡通面部 SDF v2 · 先看转光，再做贴图

![上排为网页左右侧面与正面，下排为 UE 双侧光和转头实拍](docs/showcase/zh/sculpt.jpg)

[拖动模型](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=anime-face-sdf)检查颧骨、下颌和双耳，再调主光方位角。默认素面，闭眼线稿与刘海可单独开启。上排网页用完整半身像，下排 UE 用同源 OBJ 头壳和 65 个原生表达式验证阈值。耳颈、线稿与发型属于预览。

![清透赛璐璐、冷峻工业、复古厚涂、素模对照](docs/showcase/zh/looks.jpg)

<details>
<summary>用六帧蒙版融合并导出两种 PNG</summary>

![面部 SDF 控制区](docs/showcase/zh/face.jpg)

选「多帧阴影融合」并载入六帧示例。白色受光、黑色背光。二维欧氏距离变换在相邻蒙版之间插值。可导出单通道 SDF 或双向阈值图。后者在 RGBA8 中将两侧各 16 位拆成 R+B 和 G+A，须保留 Alpha、关闭 sRGB，配套使用 FaceShape。

![六帧蒙版、融合结果和 PNG 输出](docs/showcase/zh/fusion.jpg)

</details>

### 四种细节，网页与 UE 上下对照

![六边形护盾、冷却环、灼烧溶解、FlowMap 双相流动](docs/showcase/zh/effects.jpg)

[护盾](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=hex-energy-shield)逐格破裂和恢复。[冷却环](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=fx-gauge)让 UMG TextBlock 负责数字。[灼烧溶解](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=recipes&id=noise-dissolve)使用双面 Masked，裁切值 0.5。FlowMap 的 BaseTex 开 sRGB，三张向量图关 sRGB，保留 128 中性值。

## 贴图、动画和引擎接入

### 画流向与等高线

打开[自动涡流](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=noise-lab&id=eddy&channel=flow&motion=1)看青色箭头。切到[手绘](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=noise-lab&id=eddy&channel=flow&brush=1&motion=0)，沿河道拖动，开启流动预览核对方向。[等高线](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=noise-lab&id=contours)可用于制作山体高度遮罩。

![自动涡流与流向箭头](docs/showcase/zh/flow.jpg)

<details>
<summary>看手绘向量与等高线生成器</summary>

![手绘流向](docs/showcase/zh/paint.jpg)

![地形等高线](docs/showcase/zh/contours.jpg)

</details>

### 贴图工坊

先[合成序列图](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=textures&id=flipbook)，再把独立遮罩放进[RGBA 通道](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=textures&id=pack)。选择 ORM 或 MaskMap，逐通道检查 1−x 反转与 Alpha。用[渐变 Ramp](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=textures&id=ramp)做查找表，用[四方连续](https://ndot.zhuoyulabs.com/?lang=zh&page=optics&tab=textures&id=seamless)将边缘平移到中央，再用 3×3 高对比度找重复花斑。

<details>
<summary>查看四个工具的实际界面</summary>

![序列图合成](docs/showcase/zh/flipbook.jpg)

![通道打包与拆包](docs/showcase/zh/pack.jpg)

![渐变查找表](docs/showcase/zh/ramp.jpg)

![平铺接缝检查](docs/showcase/zh/tile.jpg)

</details>

### Soft VAT · 固定拓扑的顶点动画

[烘焙蝶翼](https://ndot.zhuoyulabs.com/?lang=zh&page=shaders&tab=vat)，输出基准网格、位移与法线图和解码参数。顶点顺序要稳定。位移 PNG 上下半区分存高低字节，按示例用查表 UV 和帧号解码。Unity 单 UV 示例用 OBJ，导入后检查 X 轴与行方向。拓扑变化和刚体破碎需另做管线。

![Unity URP 实测的等高线与蝶翼 VAT](docs/showcase/zh/urp.jpg)

<details>
<summary>查看浏览器烘焙与回放</summary>

![蝶翼动画烘焙预览](docs/showcase/zh/vat.jpg)

</details>

Unity 2022.3 URP 实拍覆盖等高线和蝶翼回放。蝶翼样例有 4,100 个查表顶点、37 帧。Flow 与 WaveWrite 此次验证了脚本编译、导入与资源设置，尚未验证和 UE 整套画面一致。

### 性能排查 · 从异常像素找到绘制调用

先看[性能审核](https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=audit)，再按症状检索[18 条故障诊断](https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=triage)。复制 UE 控制台指令或按 Unity 检查步骤定位问题，通过[RenderDoc](https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=renderdoc)复查一次绘制。最后用[预算计算器](https://ndot.zhuoyulabs.com/?lang=zh&page=profiling&tab=budget)比较尺寸、格式与 Mip 成本。

![按症状搜索的故障诊断](docs/showcase/zh/triage.jpg)

<details>
<summary>打开性能地图、抓帧步骤、引擎诊断和预算界面</summary>

![性能地图](docs/showcase/zh/map.jpg)

![抓帧指南](docs/showcase/zh/capture.jpg)

![UE 指令](docs/showcase/zh/commands.jpg)

![Unity 排查工具](docs/showcase/zh/unity.jpg)

![预算计算器](docs/showcase/zh/budget.jpg)

</details>

### 自动导入和材质实例

1. 在材质页查看成本与移动端降级建议。表达式和采样节点数量不能代替 GPU 指令数。
2. **UE** 将 Python 和配套 PNG 放在同一目录，按脚本开头说明在编辑器执行。脚本准备贴图、母材质和 MI。粘贴原生节点，指定同名纹理，连接输出并保存。把 MI 赋给物体，双击实例勾选参数调节。
3. **Unity** 将 C# 脚本放进指定 Editor 目录，按通道导入贴图，执行 Tools → N-DOT 中的 Setup，再连接 HLSL 或 Shader Graph。水面需要两张 RG32F 缓冲交替读写，初始化和重置时 RG 均设为 0.5。

<details>
<summary>查看成本说明与双引擎脚本入口</summary>

![成本与移动端建议](docs/showcase/zh/cost.jpg)

![双引擎自动导入](docs/showcase/zh/setup.jpg)

</details>

## 离线使用与实测边界

联网打开[工作台](https://ndot.zhuoyulabs.com/?lang=zh)，等资源缓存完成再断网重开。已取得单文件版时，直接用 Chrome 打开 index.html，无需本地服务。WebGL 2 和浮点渲染目标支持因设备而异。此仓库只展示说明与实拍。

UE 5.8.4 实跑了 Valley、Flow、WaveWrite 导入脚本。此前在一台 Adreno 750 设备上，3200 × 1440 山谷场景的 GPU 中位耗时为 12.68 ms，加水墨和 2 px 描边后为 14.36 ms。这是该场景的实测记录。

[材质对照](https://ndot.zhuoyulabs.com/?lang=zh&page=studio) · [提示词工作台](https://ndot.zhuoyulabs.com/?lang=zh&page=prompts&tab=workbench) · [Zhuoyu Labs](https://work.zhuoyulabs.com/) · [GitHub](https://github.com/Elviszhuoyu) · [图标授权](https://github.com/gravity-ui/icons/blob/main/LICENSE)
