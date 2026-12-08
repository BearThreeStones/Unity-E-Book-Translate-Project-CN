# 面向高级 Unity 开发者的 UI Toolkit 指南（Unity 6 版）

![](media/image2.jpeg)

![](media/image4.png)

最优秀的用户界面，往往是让人不易察觉的。

用户界面（UI）是任何游戏中至关重要的组成部分。设计得当，它能如行云流水般隐于无形，与应用程序完美融为一体；反之，若设计拙劣，则会令玩家倍感困扰，极大地削弱游戏体验。

扎实的 UI 设计是游戏视觉风格的自然延伸。现代玩家渴望精致、直观且与应用程序无缝结合的 UI。无论是展示角色的关键属性，还是呈现游戏世界的经济体系，界面都是玩家获取核心信息的首要门户。

随着 UI 变得越来越复杂，其背后的设计艺术亦水涨船高。UI 设计主要依赖两类专业人员：

**UI 美术师（UI Artist）**：熟练掌握设计、色彩、形状、字体排版以及布局的基础法则。他们针对游戏世界的目标受众展开设计，凭借对细节的敏锐洞察力打造出“像素级完美（pixel perfect）”的界面。

**UX 设计师（UX Designer）**：专注于研究用户行为以及终端用户的广泛需求。UX 设计师把控人机交互的整体方式，构建导航流程，旨在让交互体验尽可能直观而愉悦。

这些岗位与 2D 或 3D 美术师、策划紧密协作。正是通过这种跨职能合作，才诞生出更强大、更高效的 UI。

另一个核心角色是 **UI 程序员（UI Programmer）**，他们与上述岗位通力配合。UI 程序员基于选定的技术栈开展工作，建立将所有 UI 设计方案导入为功能界面的工作流程或管线，把游戏玩法代码与 UI 逻辑相互连接，并将玩家在 UI 中的交互数据回传至游戏底层系统。

在我们此前推出的电子书 [*《User interface design and implementation in Unity》*](https://unity.com/resources/user-interface-design-and-implementation-in-unity?isGated=false) 中，我们展示了 UI 美术师与设计师如何利用 Unity 的两套 UI 系统构建界面：一套是基于 GameObject 的传统系统 Unity UI（即 uGUI），另一套则是更新的 UI Toolkit。我们还深入探讨了游戏工作室如何从零开始设计 UI 并将美术资产导入游戏中。该指南基于 Unity 2021 LTS 编写。

在这本全新的电子书中，我们将重点聚焦于 Unity 6 中的 UI Toolkit。它专为极致性能与高复用性而打造，融入了源自 Web 前端的成熟工作流。具备 Web 开发背景的 UI 设计师会感到格外亲切直观，而 UI 程序员也能清晰全面地掌握 UI Toolkit 在游戏开发中的强大能力。本书采用模块化结构，各章节可按需独立阅读，是深入学习 UI Toolkit 的绝佳参考手册。

让我们正式启程。

## 主要作者与贡献者

本书以及两套 UI Toolkit 官方示例的核心作者兼创作者是 Wilmer Lin，他是一位资深的 3D 与视觉特效美术师、开发者兼教育家。

Unity 高级内容营销经理兼平面设计师 Eduardo Oriz 也对本书以及示例项目《UI Toolkit Sample —— Dragon Crashers》做出了重大贡献。

本书及示例项目《QuizU》的另一位核心贡献者是 Unity 内容营销高级经理 Thomas Krogh-Jacobsen。

### 其他 Unity 贡献者

- Camil Bouzidi（软件开发者）、Martin Côté（高级图形开发者）
- Hugo Bourret-Desmarais（高级软件开发者）、Benoit Dupuis（高级技术产品经理）、Karl Jones（高级软件工程师）
- Antoine Lassauzay（主任软件开发者）、Martin Paradis（主任软件开发者）、Stefania Valoroso（产品设计经理）

# 安装 UI Toolkit 与示例项目

![](media/image6.png)

UI Toolkit 已全面集成至 Unity 6 核心平台中，这意味着在 Unity 6 及更高版本中无需安装任何独立功能包即可直接使用。只需基于任意可用模板创建新项目，便足以跟随本指南的内容展开实践。

![](media/image7.png)

`UIElements` 是 UI Toolkit、UI Builder 及其各项功能的底层命名空间，目前均已内置于 Unity 6 中。

## 官方 UI Toolkit 示例项目

本书主要结合以下示例项目来演示和解析 Unity 项目中 UI Toolkit 的各项能力。每个示例均可在 Unity Asset Store 免费下载。

### UI Toolkit 示例项目 —— Dragon Crashers

[该演示项目](https://assetstore.unity.com/packages/essentials/tutorial-projects/dragon-crashers-ui-toolkit-sample-project-231178)在 2D 迷你 RPG 项目 [*《Dragon Crashers》*](https://assetstore.unity.com/packages/essentials/tutorial-projects/dragon-crashers-urp-2d-sample-project-190721) 的游戏切片上，采用了最新的运行时 UI Toolkit 工作流，实现了一套包含前端菜单系统的全功能界面。

**该 Demo 并非面向初学者**。它专为有经验的 Unity 开发者设计，帮助他们剖析 UI 架构并在工程中导航查看具体的实现逻辑。该 Demo 最初针对 Unity 2021 LTS 发布，此后已[更新至 Unity 6](https://www.youtube.com/watch?v=RVp3-D2nEEg)。通过该项目，你可以深入学习以下核心主题：

- 项目结构与命名规范
- 利用主题（Themes）创建多套 UI 变体，并支持横屏与竖屏两种屏幕方向
- 复杂控件的实现，例如标签页菜单、背包界面、消息弹窗或自定义控件
- 使用 **SafeAreaAPI** 确保移动设备屏幕上的内容始终在安全区域内完整显示
- 使用本地化（Localization）支持多语言切换
- 数据绑定（Data binding），大幅简化数据模型与 UI 组件之间的同步
- 常见休闲游戏界面的标准实现范例

你可以在 Asset Store 查看[视频演示导览](https://www.youtube.com/watch?v=XtQist-I3Xo)并[下载工程](https://assetstore.unity.com/packages/essentials/tutorial-projects/dragon-crashers-ui-toolkit-sample-project-231178)。

![](media/image8.jpeg)
_主屏幕可以支持横屏与竖屏显示_

### QuizU

[QuizU 演示项目](https://assetstore.unity.com/packages/essentials/tutorial-projects/quizu-a-ui-toolkit-sample-268492) 展示了一款基于 Unity UI Toolkit 构建的交互式答题游戏。该项目面向 UI 开发者，重点展示了 UI Toolkit 的工作流、事件驱动架构以及构建现代游戏用户界面的可复用设计模式。该 Demo 演示了如何：

- 利用 UXML 文件与嵌套视觉树（Visual Tree）高效组织 UI 元素层级
- 使用 USS 选择器与伪类（Pseudo-classes）应用样式规则，使可交互元素能对用户输入做出实时响应
- 使用 Flexbox 功能实现基于弹性盒的自适应响应式布局
- 使用选择器动态查询并修改 UI 元素
- 将事件处理逻辑封装在可复用的类中，实现拖拽或多点触控手势等自定义交互
- 使用事件调度系统（Event Dispatch）分阶段处理事件，并有效管理事件传播
- 使用 USS 过渡动画（USS Transitions）为 UI 元素添加流畅的动画和动效，并精细配置持续时间与缓动曲线

![](media/image9.jpeg)
_QuizU UI Toolkit 演示项目运行截图_

QuizU 最初针对 Unity 2022 LTS 发布，目前已更新并融入了 Unity 6 的全新特性。工程现已补充关于创建自定义控件、配置数据绑定以及实现本地化的教学示例。

你可以在 Asset Store [下载该项目](https://assetstore.unity.com/packages/essentials/tutorial-projects/quizu-a-ui-toolkit-sample-268492)。

# UI Toolkit 简介

![](media/image10.png)

相比传统的 Unity UI（即 uGUI）以及旧版 IMGUI（用于编辑器工具开发）系统，[UI Toolkit](https://docs.unity3d.com/6000.0/Documentation/Manual/UIElements.html) 展现出了巨大的优势。它提供了一种更现代、更灵活且更注重性能的替代方案，对于绝大多数项目都具备更出色的可扩展性。它还能贯穿整个研发管线，同时胜任编辑器工具定制与运行时游戏/应用程序界面的开发。

相比传统 UI 系统，UI Toolkit 的核心优势包括：

- **更快的迭代速度**：借助全局样式管理和实时动态编辑（Live Authoring）能力，大幅提升工作与迭代效率。
- **卓越的渲染性能**：通过渲染提示（Render Hints）与动态纹理图集（Dynamic Texture Atlas），更精准地把控游戏运行性能。
- **更优的团队协作**：将业务逻辑（C# 代码）、UI 结构（Unity XML，即 UXML 文档）与视觉样式（通过 Unity 样式表，即 USS）彻底解耦，减少版本冲突，提升团队协作流畅度。
- **高度可复用性**：在项目内部或跨项目复用样式与控件组件，且同样适用于编辑器与运行时环境。

UI Toolkit 深刻借鉴了 Web 技术的设计理念，对于熟悉 Web 开发的工程师具有得天独厚的优势。而对于首次接触 HTML/XML 这类标记语言以及级联样式表（CSS）的开发者而言，这亦是掌握一套行业主流标准工具链的绝佳契机。

![](media/image11.jpeg)
_从本质上讲，UI Toolkit 界面正是由 UXML 和 USS 文件构成的，由 UI Toolkit 核心系统驱动生成布局与外观样式_

## UI 资产

UI 资产（UI Assets）是构建用户界面的基石，主要由 [UXML](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-UXML.html) 和 [USS](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-USS.html) 文件组成。UXML（Unity XML）用于描述 UI 的内容与层级结构，类似于 HTML 和 XML 等标记语言。

USS 灵感源自级联样式表（CSS），用于定义 UI 内容的外观表现与视觉样式。在本书的后续内容中，我们将持续使用 UXML 与 USS。

![](media/image12.jpeg)
_UI Toolkit 与 Web 技术之间的异曲同工之处_

## UI Builder 概览

UI 资产既可以在你偏好的 IDE 中以手写代码的形式进行编写，也可以借助 UI Toolkit 内置的可视化工具 [UI Builder](https://docs.unity3d.com/6000.0/Documentation/Manual/UIBuilder.html) 进行可视化搭建。UI Builder 界面为美术师与设计师提供了在构建过程中实时可视化预览和编辑界面的能力。

![](media/image13.jpeg)

# 图形与字体资产准备

![](media/image14.png)

大量的 UI 设计工作通常是在 Unity 外部的数字内容创作（DCC）软件中完成的。根据 UI 美术师的风格偏好与工作习惯，UI 设计既可以在 Adobe Photoshop 这类光栅绘图软件中展开，也可以在基于矢量的工具中进行。通常情况下，每一处 UI 图形元素都会导出为带透明通道的无损位图格式（如 PNG），随后与其他 UI 元素合并打包为纹理图集（Texture Atlas），以提高运行时的渲染效率。

如果你在基于矢量的 DCC 工具中工作，需要先将矢量图形导出为光栅位图格式，以便在 UI Toolkit 中使用。欲了解更多细节，请参阅[矢量图像](#矢量图像)章节。

## 位图图像

Unity 支持绝大多数常见图像文件格式，如 PNG、BMP、TIF、TGA、JPG 以及 PSD 等。将这些格式的文件放入工程的 Assets 文件夹时，Unity 在 3D 项目中会将其默认导入为 Texture 2D 资产，在 2D 项目中则导入为 Sprite 资产。导入完成后，你可以在 Inspector 的 Texture Type字段中修改其类型。UI Toolkit 对这两种位图格式均提供原生支持。

普通纹理除包含图像尺寸与格式信息外，不附带过多额外属性；而 Sprite 则包含若干由 UI Toolkit 使用的专有属性。

### Sprite

Sprite 是专为 2D 游戏开发准备的纹理，供 `SpriteRenderer` 组件使用。Unity 中的 2D Sprite支持平铺、骨骼绑定与蒙皮动画、自定义网格，甚至包含用于 2D 光照的额外贴图。本节仅重点介绍与 UI Toolkit 相关的设置项。若想更深入了解 2D 图形技术，可参考即将发布的[*《2D 艺术、动画与光照指南（Unity 6 版）》*](https://unity.com/resources/2d-game-art-animation-lighting-unity-6-3-lts)。

绝大多数 UI 图形资产都是在屏幕空间（Screen Space）中渲染的，并不遵循 Unity 的世界坐标缩放尺度（在 3D 空间中 1 个世界单位代表 1 立方米）。尽管 UI Toolkit 会统一管理这些图形的缩放，但Sprite 的 **PPU（Pixels Per Unit，每单位像素数）** 仍会影响 Sprite 在 UI 中的初始尺寸。例如，若你的 Sprite 预期在每个网格单位内具备 128 像素的分辨率，请将 PPU 设为 128。

Sprite Editor提供了修改图形的实用工具，例如使用蓝色控制柄进行裁剪，或使用绿色控制柄进行切片。这些工具使你能够实现平铺图形或采用 [9-slice（九宫格切片）](https://docs.unity3d.com/6000.0/Documentation/Manual/sprite/9-slice/9-slicing.html) 技术——这是创建可伸缩 UI 元素的通用工业级做法。

Sprite 在本质上是映射在扁平矩形 3D 网格上的 2D 纹理。默认导入时，其配置为 **Mesh Type**: **Tight**。该选项会自动贴合调整网格顶点，紧密包裹 Sprite 的不透明像素轮廓。这能有效减少由于透明区域重叠导致的过度绘制（Overdraw，即 GPU 在单帧内对同一屏幕像素点反复着色渲染多次），从而显著提升性能。你也可以在 Sprite Editor 的 Outline 模块中手动调整并优化该网格。

**Sprite Mode** 是可以在 Sprite 资产的 Inspector 中配置的重要属性，包含以下模式：

- **Single（单张）**：默认模式，整个图像文件仅包含单个图形元素。
- **Multiple（多张）**：若纹理源文件中包含多个不同子元素，请选择该模式。随后在 [Sprite Editor](https://docs.unity3d.com/6000.0/Documentation/Manual/sprite/sprite-editor/automatic-slicing.html) 中框选切片各个元素的位置，以便 Unity 将其切分为独立的子资产。切片完成后，每个图形都将成为独立的 Sprite，可在 UI Toolkit 中单独引用。
- **Polygon（多边形）**：最适合圆形或规则多边形图像。该模式有助于生成与图像形状高度贴合的几何轮廓，从而获得更干净精准的边缘。

### 渲染纹理资产

Render Texture（渲染纹理）是摄像机 Viewport 画面在每帧更新时截取并渲染到的纹理表面。通过菜单 **Assets > Create > Rendering > Render Texture** 即可创建，并在相机组件的 Output 属性中进行引用。随后，你可以将此类纹理应用于 UI Toolkit 中，用以呈现小地图、角色选择界面的动态 3D 模型预览，或任何需要无缝集成到 UI 中的游戏内实时画面。

在示例项目 *[UI Toolkit Sample: Dragon Crashers](https://assetstore.unity.com/packages/essentials/tutorial-projects/dragon-crashers-ui-toolkit-sample-project-231178)* 中，等级仪表盘内的角色 3D 预览以及 UI 按钮上方叠加的粒子特效，均是通过渲染纹理实现的典型案例。

另一种反向使用场景同样可行：即希望将 UI 界面投射显示在游戏世界内的某个物体上。例如，设想在游戏中有一台 3D 电脑终端模型，其屏幕上显示着使用 UI Toolkit 制作的具备交互功能的操作系统界面。你可以将 UI Toolkit 界面渲染至一张渲染纹理中，在 `Panel Settings` 和相机中完成配置，并将其赋予 3D 模型的材质球。

![](media/image15.jpeg)

![](media/image16.jpeg)
_Render Texture 设置与简易测试_

需要格外注意的是：渲染纹理的计算开销较高。请务必克制谨慎使用，并配合 Unity Profiler 对项目进行性能分析以确保帧率稳定。对于没有复杂后台玩法渲染的全屏纯菜单界面，采用这种方式增加额外动效通常不会构成严重的性能瓶颈。

### 2D PSD 导入器

除非项目中安装了 2D PSD Importer 功能包，否则 Unity 会默认将 PSD（Adobe Photoshop 文件）作为扁平化的一张合层纹理进行导入。PSD 文件的优势在于能将多层图层归档在单个文件中，几乎所有主流 DCC 工具均支持导出为该格式。

![](media/image17.png)

_在 Photoshop 中制作 UI 资产：通常每个元素都拥有专属的图层、图层组或被封装为智能对象（Smart Object）。智能对象允许你隔离编辑各个独立部件，且即便后续在主画板中缩放，也能始终保留元素的原始分辨率_

PSD 文件直接导入 Unity 的流程极大地简化了工作流，无需手动导出每个图层并避免了每次设计微调时重复导出的繁琐环节。

通过 Package Manager 安装 [2D PSD Importer](https://docs.unity3d.com/Packages/com.unity.2d.psdimporter%4010.0/manual/index.html) 功能包后，请在 Inspector 中确认 PSD 文件的导入设置。

![](media/image18.jpeg)
_在 Inspector 中选中 PSD Importer 查看文件处理选项_

处理 UI 资产时，请在 Inspector 的 **Character Rig** 下取消勾选 **Use as Rig** 选项。该选项仅用于 2D 角色骨骼动画，对 UI 元素毫无必要。此外，你还可以设置图层导入策略（如忽略隐藏图层、按图层将对象分组等）。

![](media/image19.jpeg)
_切换至 PSD Importer 获取更丰富的导入控制选项_

从 PSD 自动生成的 Sprite 位于 Project 视图中，其用法与普通 Sprite 完全一致。你可以像处理常规 Sprite 资产一样，在 Sprite Editor 中进行切片裁切、更改几何边缘轮廓，或调整 Pixels Per Unit（PPU）。

> [!TIP]
> **提示：迭代式设计**
>
> 每次保存 PSD 文件时，Unity 都会自动刷新该文件中包含的所有 Sprite。这使你能够快速制作占位原型并在 Game 视图中实时查看变更、迅速迭代。这种即时上下文预览的工作流不仅能大幅节省开发时间，更无需频繁替换文件或请求团队其他开发人员的协助，从而切实提升工作质量与协同效率。

### 矢量图像

尽管在撰写本书时矢量格式支持仍处于开发阶段，但它在 UI Builder 中已可作为背景图像的备选项。然而，光栅图像（Sprite 与 Texture）仍然是目前 UI Toolkit 官方推荐的主力图像格式。

若想抢先测试该项功能，你需要安装 Vector Graphics 功能包（目前仍处于 Preview 预览阶段，默认在 Package Manager 中隐藏）。请按照[官方文档](https://docs.unity3d.com/Packages/com.unity.vectorgraphics%402.0/manual/index.html)的指引完成安装。该功能包提供了一项用于将矢量图形细分为多边形网格的细分曲面级别（Tessellation Level）设置。在 **Generated Asset Type** 设置项中，请选择 **UI Toolkit Vector Image**，以便在 UI Toolkit 中顺利调用。

![](media/image20.jpeg)
_借助 Vector Graphics 功能包，可以在有限范围内测试在游戏或 UI 中使用 SVG 矢量图像_

目前，SVG 文件在渲染时会被三角化细分为多边形，这在一定程度上限制了矢量图形的核心优势。当大幅度放大时，你可能会观察到折线状的多边形边缘，而非矢量图特有的平滑圆弧。在本书编写期间，UI Toolkit 尚未对此开启抗锯齿支持。

未来矢量支持的最终稳定版预计将原生支持真正的矢量数学轮廓绘制，届时将不再依赖独立的 Vector Graphics 预览包。

### 字体

UI Toolkit 支持 Font 与 FontAsset 两种字体格式：

- **Font**：支持 TTF 或 OTF 等标准字体格式，主要用于向下兼容旧版。Unity 会在后台自动将其转换为 FontAsset。
- [FontAsset](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-font-asset.html)：官方推荐格式。它允许你在不破坏原始字体文件的前提下，对字距微调（Kerning）或基线偏移（Baseline）等高级排版参数进行精确控制。这对于游戏中常见的高风格化美术字体尤为实用。

    - FontAsset 还提供了对字体图集生成逻辑的精密把控，包括字符集范围、贴图分辨率以及[图集填充选项（Atlas population options）](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-font-asset.html)。这些设置能够显著压缩内存占用，尤其是在处理包含海量字形字符的 Unicode 东亚语言字体时至关重要。

### 纹理打包器

将大量 2D 碎图合并打包至同一张纹理中，是减少 Draw Call并优化显存占用的通用工业级方案。UI Toolkit 目前支持两套图集打包系统。

### Sprite Atlas

![](media/image21.jpeg)
_来自《UI Toolkit Sample —— Dragon Crashers》的典型游戏 UI 图集_

[Sprite Atlas](https://docs.unity3d.com/6000.0/Documentation/Manual/sprite/atlas/atlas-landing.html) 是 Unity 面向 2D 游戏开发与 Sprite 打造的合图工具，同样完全适用于 UI 图形资产。它能自动收集同一工程文件夹内的散图资产，集中烘焙为包含 Sprite 纹理、法线贴图及遮罩图的图集。它还支持平台特化变体，并提供完备的 [API](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/U2D.SpriteAtlas.html) 供开发者深度定制。Sprite Atlas 通常用于在编辑器期预先烘焙资产，而非在运行时动态打合。

### 动态图集

![](media/image22.jpeg)
_在 Unity 编辑器中生成并在纹理图集查看器中显示的动态图集；图集在不超过最大允许纹理尺寸的前提下，以 2 的倍数沿水平与垂直方向动态扩展_

对于未预先使用 Sprite Atlas 打包的 UI 散图，UI Toolkit 会在渲染前置通道（Pre-pass）中，自动利用[动态图集（Dynamic Atlas）](https://docs.unity3d.com/Manual/UIE-control-textures-of-the-dynamic-atlas.html)功能将它们动态打包进运行时合图中。

视觉元素中引用的散图将根据 UI Document 关联的 `Panel Settings` 中设定的准则进行合图。例如，你可以定义纳入合图的最小或最大纹理尺寸限制，或根据特定属性过滤图像。你可以在 UI Toolkit Debugger 的 Texture Atlas Viewer（纹理图集查看器）中实时预览生成的图集状态。

动态图集机制既能在运行时工作，也能在编辑器下生效，非常适用于玩家背包物品栏等需要动态加载和生成 UI 元素的场景。

关于图形资产的常规最佳实践：

- 一旦着手绘制线框草图与视觉概念稿，请务必在绘图软件中设定最高目标分辨率，以彻底避免后期被迫重画返工。例如，若规划支持 4K 超高清画质，请直接以 4K 作为最低工作基准分辨率。
- 严禁在光栅位图生成后对其进行向上放大拉伸。这会导致像素模糊失真，严重拉低画面品质。相反，应当始终以最高目标分辨率为基准绘制，在从图形工具导出时再向下裁切压缩采样。
- 若采用矢量设计，后期调整尺寸会从容许多。但仍需始终遵循统一的参考分辨率（Reference Resolution），确保所有资产具备协调的相对缩放比例——例如保持元素轮廓线宽风格的一致性。
- 若处于原始资产分辨率低于实际需求的尴尬境地，可尝试借助 Sprite Editor 内置的 [2D Enhancers](https://muse.unity.com/en-us/explore) AI 超分辨率放大功能尝试修复。
- 充分发挥 [2D PSD Importer](https://docs.unity3d.com/Packages/com.unity.2d.psdimporter%4010.0/manual/index.html) 的优势，将 PSD 源文件直接存放在 Unity 工程内。一旦在外部保存 PSD，图层的任何更改都将瞬间实时同步至 Unity。放置在工程内的 PSD 还能同时纳入[版本控制系统（Version Control）](https://docs.unity.com/ugs/en-us/manual/devops/manual/unity-version-control)。
- 建立自动化的资产导入流程。杜绝每次导入新图都靠人工反复核对修改配置的低效做法。利用 [Preset（预设）](https://docs.unity3d.com/Manual/Presets.html) 功能，你可以将一套配置保存为模板，并自动批量应用到指定文件夹下的同类资产上。
- 若需要更进一步的工程自动化（例如合规性校验或批量重写属性参数），可接入编写 [AssetPostprocessor](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/AssetPostprocessor.html) 扩展脚本。

# UI Builder

![](media/image24.png)

_UI Builder 可通过编辑器顶部菜单 **Window > UI Toolkit > UI Builder**（窗口 > UI Toolkit > UI Builder）打开_

UI Builder 允许你在集成于主编辑器的可视化工作区内直观地创建、检查与修改 UXML 和 USS 文件。让我们了解 UI Builder 的核心界面结构：

**1. StyleSheets（样式表面板）**：在这里你可以集中管理布局与排版样式规则（即 USS 选择器），并在多个 UXML 文档与 UI 元素之间高效共享样式。

**2. Hierarchy 窗口**：类似于 Scene 视图，树状展示当前 UXML 文档中所有视觉元素（Visual Elements）的父子嵌套结构。

**3. Library（组件库面板）**：包含开箱即用的预设控件或自定义控件（如按钮 Button、标签 Label、滑块 Slider 等），可直接拖拽至 Hierarchy 窗口中。你还可以从这里将其他 UXML 模板（Templates）嵌套实例化到当前 UXML 中。

**4. Viewport**：直观展示界面的实际外观；你可以在 Canvas 画布中直接借助 Gizmo 控制柄可视交互编辑元素。

**5. Code Previews（代码预览面板）**：实时展示 UI Builder 在后台自动生成的代码，涵盖 UI 文档结构（UXML）与样式表定义（USS）。可能需要适当拉大窗口以便完整查看代码细节。

**6. Inspector**：用于检查和修改当前选中的视觉元素或 USS 选择器的各项属性（Attributes）与样式配置（Style Properties）。

> [!TIP]
> **提示：保存 UI 资产**
>
> 在 UI Builder 中，可以通过 **Viewport** 菜单（**File > Save**）保存修改，此操作将同步保存所有已打开的 UXML 与 USS 文件。
>
> 与传统 Unity UI（UGUI）不同的是，在 UI Toolkit 中，即便游戏正在编辑器中运行（Play Mode），你也可以实时进行交互编辑并修改 UI。当文件处于未保存状态时，UI Builder 画布顶部的标题栏文件名旁边会出现星号标识（`*`），提示存在未保存的更改。

## 画布背景

开启画布背景能够帮助你在特定的底色或背景图之上直观审视元素的样式效果。在 Hierarchy 窗口中选中 UXML 根节点，然后挑选与最终游戏画面相近的画布背景，以便在真实的上下文环境中客观评估样式调整效果。

画布背景提供了以下几种选项：

- **Background Color（背景颜色）**：配置特定的纯色色调，模拟游戏环境的基础底色。
- **Image（图像）**：选取一张 Sprite 或 Texture作为背景图（在对照还原美术概念稿与参考设计图时极为便利）。
- **Camera（摄像机）**：将当前游戏运行视角的实时画面投射到背景中，让你能够直接在游戏实际场景之上审阅 UI 表现。

![](media/image25.jpeg)
_新 UXML 文档的画布：利用 Color（颜色）与 Image（图像）选项调整其外观_

## Viewport 设置

若要漫游工作区，可以调整缩放级别（范围在 25% 至 500% 之间），或选择 **Fit Canvas（适应画布）** 选项，系统将自动根据当前窗口可用尺寸智能自适应缩放 Viewport。

使用 **Preview（预览模式）** 可以在避免意外误触编辑元素的前提下检查 UI 动态效果。激活时，Viewport 还能实时响应特定的鼠标事件样式（例如悬停 hover、聚焦 focus 等伪类状态）。

> [!TIP]
> **提示：匹配 Game 视图与主题预览**
> 
> ![](media/image26.jpeg)
>
> 若要模拟近似运行时的 UI 渲染比例，可在 Hierarchy 窗口中选中当前加载的 UI Document（UXML）根项，并勾选 **Match Game View**。该操作会将 Viewport 尺寸自适应调整为项目的参考分辨率（Reference Resolution）。请记住，修改此参数不会影响 UI 文件本身的实际数据，仅用于编辑器 Viewport 的可视化呈现。此外，在 UI Builder 中你还可以实时预览项目中所应用的不同主题（Theme），相关特性将在本指南后续章节中详细解析。

# 布局

![](media/image28.jpeg)

_UI Builder 为构建高响应式的弹性布局提供了全套专业工具_

本节将系统梳理在 UI Builder 中搭建自适应布局的关键步骤。

[UI Builder](https://docs.unity3d.com/6000.0/Documentation/Manual/UIBuilder.html) 是一款“所见即所得”（WYSIWYG）、对设计师高度友好的专业工具，能让你在无需编写一行代码的前提下高效产出 UXML 与 USS 文件。尽管部分工程团队偏好纯代码方式开发 UI，但 UI Builder 赋予了美术师掌控创意的自由度，带来了生产力质的飞跃。当你在 UI Builder 中调整参数时，系统会在后台实时生成代码；你在 UI Builder 中创建的任何内容，均可 100% 无缝转换为 UXML 与 USS 代码实现。

高效构建自适应响应式布局是采用 UI Toolkit 和 UI Builder 的核心优势之一。对于需要面向不同屏幕分辨率与高宽比的多平台游戏而言，弹性自适应布局是绝对不可或缺的刚需特性。

下图展示了一个 UXML 文件及其在 UI Builder 的 UXML Preview（代码预览）面板中呈现的代码内容。在 UI Builder 中，通过菜单 **File > New** 创建新文件，随后点击 **Save As** 予以保存。

![](media/image29.jpeg)
_点击代码预览窗口右上角的图标，可以在首选外部 IDE 中直接打开并编辑该文件_

![](media/image30.png)

在下方 UXML 示例代码中，可以看到[视觉元素（Visual Elements）](https://docs.unity3d.com/6000.0/Documentation/Manual/UIB-structuring-ui-elements.html)使用类似 HTML 的开闭尖括号标签标记语言来表达。例如，定义一个开始游戏按钮的标准语法如下：

```xml
<engine:Button text="START" name="start-game button" />
```

## 核心运行时组件

UI Toolkit 的视觉元素并不会直接暴露在 Scene 视图中。虽然在 UI Builder 中你可以实时预览界面，但 Game 视图才能提供针对目标真实分辨率的最精准呈现。若想在 Game 视图中正确渲染 UI，场景中的 GameObject 必须挂载 **UI Document** 组件，并引用一个 **Panel Settings** 资产以及一个 **Visual Tree** 资产（即 UXML 文件），如下图所示：

![](media/image31.jpeg)
_UI Document 组件配置 Inspector_

[UI Document 组件](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-create-ui-document-component.html)决定了在屏幕上渲染呈现哪一份 UXML 内容，并且默认自带一个关联的 `Panel Settings` 资产。**Sort Order（排序顺序）** 字段决定了在使用相同 `Panel Settings` 的多个 UI Document 之间彼此的前后遮挡层叠次序。

你可以通过 Inspector 中的 **Add Component** 菜单将该组件挂载到 GameObject 上；或者直接在 Hierarchy 窗口中右键点击，选择 **UI Toolkit > UI Document**，系统会自动创建对象并自动配置好 `Panel Settings` 资产。

`Panel Settings` 资产在底层定义了 UI Document 组件在运行时的实例化逻辑、渲染管线接入方式及屏幕适配规则。一个项目完全可以拥有多套 `Panel Settings` 资产，以支撑截然不同的 UI 呈现风格。例如，如果游戏中同时包含常驻 HUD 界面与全屏战术小地图，这些具有特殊渲染需求的 UI 可以各自绑定专属的 `Panel Settings`。

通过菜单 **Assets > Create > UI Toolkit > Panel Settings Asset** 即可创建该资产。它会被保存在项目资产文件夹中，随后便可指派给GameObject 上的 UI Document 组件。

## 响应式布局：Flexbox

UI Toolkit 基于 [Yoga](https://yogalayout.com/) 进行视觉元素的空间定位。Yoga 是一款实现了 [Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) 核心子集的 HTML/CSS 布局引擎。如果你此前对 Yoga 和 Flexbox 较为陌生，本章将带你快速掌握 UI Toolkit 布局引擎的核心运作原理。

Flexbox（弹性盒布局）是一种将子项排列为行（Row）或列（Column）的标准布局方法。

Flexbox 架构非常适合构建复杂而条理清晰的 UI 布局。它具备以下显著优势：

- **自适应响应式 UI**：Flexbox 将所有内容组织为一个由矩形盒子（容器）构成的网格体系。你可以将这些元素以父子层级进行嵌套，并运用简单的几何规则在屏幕上空间排列。子元素会自动随父容器的尺寸变化而做出响应。响应式布局能够自适应不同的屏幕分辨率与尺寸，使你面向多平台发布变得游刃有余。
- **化繁为简的样式管理**：样式定义了控制视觉元素美学外观的简洁规则。一套样式可以同时应用到成百上千个元素上，且样式的任何变更都会瞬间实时反映到整个 UI 上。这促使 UI 设计聚焦于一致且可复用的全局样式体系，而非单独针对孤立元素的琐碎调整。
- **业务逻辑与视觉设计解耦**：UI 布局与样式从业务代码中彻底剥离解耦。这有助于设计师与程序员并行开展工作而不会相互破坏依赖关系，让每位协作者都能专注于自身最具价值的专长领域。

![](media/image32.png)
_逻辑与设计彻底解耦：程序员将视觉元素与游戏底层业务逻辑相连接，而设计师专注于为其定义视觉样式_

## 视觉元素

在 UI Toolkit 中，构建每个界面的基本单元就是视觉元素。`VisualElement` 是所有 UI Toolkit 元素（按钮 Button、图像 Image、文本 Text 等）的公共基类。可以将它们直观地理解为 UI Toolkit 世界中的 `GameObject`。

由一个或多个视觉元素构成的 **UI 层级树**被称为[**视觉树（Visual Tree）**](https://docs.unity3d.com/Manual/UIE-VisualTree.html)。

![](media/image33.png)
_简化的视觉树 UI 层级结构（左）及其最终屏幕呈现效果（右）_

多个视觉元素的组合结构被序列化保存在 [UXML](https://docs.unity3d.com/Manual/UIE-UXML.html) 文件中。UXML 记录了层级树拓扑结构、元素的弹性布局规则，以及内联样式属性（若未单独引用样式表 USS 的情况下）。

在进一步深入 UI Toolkit 之前，首先需要透彻理解 **Flexbox 弹性盒布局** 的基础法则，这可以通过 UI Builder 中的基础视觉元素直观呈现。

## 视觉元素定位

在设计 UI 界面线框时，应将每个独立屏幕页面视作一组视觉元素的集合。思考如何将屏幕解构为水平横向堆叠或垂直纵向排列的盒子，以及是否需要子级嵌套盒子来进一步组织信息。

在下方示例中，一个大型容器视觉元素作为底框，左侧放置导航菜单栏及其子项，并通过独立的子视觉元素分别代表各个菜单按钮。

![](media/image34.png)
_工程最佳实践：先绘制详尽的界面原型或线框图（左），识别并拆解出元素区块，随后在 UI Toolkit 中逐一还原复刻设计（右）_

UI Builder 为视觉元素提供了两种定位模式（Position）：

- **Relative（相对定位）**：新创建视觉元素的默认设置。子元素遵循父容器的 Flexbox 规则进行排布。例如，若父元素的 **Direction（主轴方向）** 设为 **Row（行）**，子元素将从左向右依次横向排列。相对定位会根据以下规则动态缩放和移动元素：
  - **父元素的尺寸或样式规则**：若通过 **Padding（内边距）** 或 **Align > Justify Content（对齐 > 主轴对齐）** 修改了父容器设置，其子元素会随之自动调整。
  - **子元素自身的尺寸与约束规则**：若子级视觉元素拥有自身的最小或最大尺寸限制，布局引擎同样会严格予以尊重并协同计算。

UI Toolkit 会智能协调处理父子元素之间的布局冲突（例如，若子元素的最小宽度超出了父容器宽度，将发生溢出裁剪）。

![](media/image35.jpeg)
_任何视觉元素均可配置的定位模式选项_

- **Absolute（绝对定位）**：在该模式下，视觉元素的位置直接锚定于父容器（类似于 Unity UI 在 Canvas 画布下的锚点机制）。虽然自身尺寸或影响其子项的规则仍然生效，但该元素本身将直接悬浮覆盖在父容器之上，完全忽略 **Grow（放大）**、**Shrink（缩小）** 或 **Margin（外边距）** 等弹性盒规则。

绝对定位元素可以使用 **Left（左）**、**Top（上）**、**Right（右）** 和 **Bottom（下）** 属性作为绝对距离锚点。例如，将 Right 与 Bottom 同时设为 0，可将按钮强制固定在父容器的右下角。

![](media/image36.jpeg)
_左侧蓝色视觉元素采用 Relative 相对定位，父元素 Flex 设置为 Direction: Row；右侧蓝色视觉元素采用 Absolute 绝对定位，完全忽略父级的 Flexbox 弹性排布规则_

对于常驻显示、层级分组复杂或包含大量子元素的常规 UI，应优先使用 **Relative 相对定位**。

而 **Absolute 绝对定位** 则非常适合临时性弹出 UI（如弹窗对话框）、不干扰主体排版的纯视觉装饰点缀物，或是需要跟随游戏内 3D 实体屏幕位置实时移动的动态元素（例如角色头顶的血条）。

## 尺寸设置

请记住，视觉元素在本质上仅仅是容器。在 Unity 6 中，视觉元素的默认 **Grow** 属性被预设为 1，这意味着它们会自动占满父容器内的所有可用空间。除此之外，除非它们内部填充了具备固定尺寸的子元素，或者你为其显式配置了特定的 **Width（宽度）** 和 **Height（高度）**，否则空元素本身不占据额外尺寸。

![](media/image37.jpeg)
_视觉元素的尺寸配置面板_

Width 和 Height 字段精确定义了元素的尺寸。**Max Width** 与 **Max Height** 限制了元素允许拉伸扩展的最大上限；同理，**Min Width** 与 **Min Height** 则限制了元素允许压缩收缩的最小下限。你可以使用像素（px）或百分比（%）来覆盖默认的 auto 自动计算规则。这些设定将深刻影响后文即将探讨的 Flex 弹性伸缩逻辑。

## Flex 弹性属性设置

当采用 Relative 相对定位时，Flex 属性直接掌控了元素在受限空间内的形变行为。强烈建议在实际编辑器中动手调节以直观感受其特性。

**Basis（基准值）** 指的是在执行任何 Grow 放大或 Shrink 缩小比例运算之前，该元素所持有的初始默认宽度或高度：

- 若 **Grow** 设为 1，该元素将主动瓜分占满父元素在主轴方向上的全部剩余空间；若设为 0.5，则占据剩余可用空间的一半。
- 若 **Grow** 设为 0，该元素绝不会超出其当前 Basis 基准尺寸进行拉伸。
- 若 **Shrink** 设为 1，当父容器空间不足时，该元素将主动按比例压缩收缩，以完全容纳在父容器内。
- 若 **Shrink** 设为 0，该元素拒绝任何压缩，在空间不足时将直接溢出父容器边界。

![](media/image38.jpeg)
_Basis、Grow 与 Shrink 属性调节示例_

上图展示了 Basis 是如何与 Grow 和 Shrink 选项相互配合运作的：

1. 绿色元素配置 Basis 为 80%，精准占据可用空间的 80%。
2. 将 Grow 设为 1 后，绿色元素得以自由扩张拉伸，填满整个富余空间。
3. 当加入黄色元素后，容器空间出现拥挤。绿色元素回退至占据 80% 基础空间。
4. 将 Shrink 设为 1 后，绿色元素主动被动压缩自身尺寸，以让出空间容纳黄色元素。
5. 此时两个元素的 Shrink 数值均为 1，它们按照均等比例同等收缩，共同适配于容器空间中。

正如所见，具备固定像素尺寸的元素（图 3 至 5 中的蓝色方块）不会响应 Basis、Grow 或 Shrink 的伸缩运算。

> [!TIP]
> **提示：计算视觉元素尺寸的运算步骤**
>
> 当使用 Relative 相对定位时，布局引擎会结合 Size（尺寸）与 Flexbox（弹性盒）设置来计算每个元素的最终呈现大小。视觉元素尺寸的完整求解过程包含以下步骤：
>
> 1. 布局系统首先根据 **Width（宽度）** 与 **Height（高度）** 属性计算元素的基础尺寸。
> 2. 布局引擎检查父容器中是否存在额外的剩余空间，或者其子元素是否已经超出了可用空间（发生溢出）。
> 3. 若存在额外可用空间，布局系统会查找 **Flex > Grow** 设置非零的元素，并根据该权重因子分配额外空间，相应放大扩展子元素。
> 4. 若子元素整体超出了可用空间，**Flex > Shrink** 数值非零的元素将按对应比例缩小尺寸。
> 5. 随后综合考虑影响元素最终尺寸的其他所有属性（如 **Min-Width**、**Flex-Basis** 等）。
> 6. 布局引擎最终应用已解析的最终尺寸（Resolved Size）。

**Direction（主轴方向）** 设置决定了子元素在父容器内部的排布流向。在 Hierarchy 树状层级中排在前面的子元素将优先靠前排列，位于层级底部的元素最后排列。

**Wrap（换行控制）** 设置决定了布局引擎是将所有子项强行压缩在一行/列中（No Wrap 不换行），还是在超出边界时允许顺延折行排布至下一行/列（Wrap 换行，或 Wrap Reverse 反向换行）。

![](media/image39.jpeg)
_UI Builder 中的父子视觉元素：采用相对定位，并展示不同的 Direction 与 Wrap 组合效果_

## 对齐设置

对齐设置掌控着子元素如何相对于父容器进行对准基线。配置父容器的 **Align > Align Items（交叉轴对齐）**，可将子元素沿交叉轴（与 **Flex > Direction** 主轴正交垂直的轴向）靠起始端、居中或靠末端对齐。

**Stretch（拉伸）** 选项同样沿交叉轴生效，使子元素自动填满交叉轴厚度，但可能会受到子项自身 Min/Max 极值尺寸的限制（此项为默认行为）。同时，**Auto** 选项表明布局引擎会根据上下文其他参数全自动抉择对齐策略。建议显式指定明确的对齐选项以获得绝对的排版把控力，将 Auto 仅保留在特定自适应场景下使用。

在 **Align > Justify Content（主轴对齐）** 中，可以定义布局引擎如何在主轴方向上分配子元素之间的空隙分布。子元素可以紧密靠拢聚拢在一起，也可以利用所有剩余空间等距分散排列。**Flex > Grow** 与 **Flex > Shrink** 的配置会协同影响最终的分布形态。

![](media/image40.jpeg)
_在 Direction 设为 Row 的父容器上应用的 Align 与 Justify 对齐设置；请注意，定位与尺寸参数会共同影响最终输出_

**Align Self（自身对齐）** 允许子容器脱离父级的统一交叉轴对齐约束，单独为自身指定靠起始端、居中或靠末端对齐。

## 外边距与内边距

利用 Margin 与 Padding 设置可以在视觉元素及其承载的内容周围开辟呼吸留白区域。Unity 采用了一套标准 CSS 盒模型（Box Model）的变体，如下图所示：

![](media/image41.jpeg)
_UI Builder 中配置了 Size、Margin、Border 与 Padding 的视觉元素；具备固定宽高尺寸的元素可能会超出容器范围发生溢出_

- **Content Space（内容空间）**：容纳核心视觉资产（文本、图像、交互控件等）的核心有效区域。
- **Padding（内边距）**：定义紧随内容空间外围、位于边框（Border）内侧的空白缓冲区域。
- **Border（边框）**：介于内边距与外边距之间的实体边界线。边框支持着色与圆角处理。若赋予边框厚度，边框将向内侧延展生长。
- **Margin（外边距）**：类似于内边距，但它开辟的是边框外侧的空白隔离带。对于 Absolute 绝对定位元素，Margin 设置不会生效，但可以通过 Position 偏移属性相对于锚点创建外侧间隙。

## 背景与图像

在 UI Toolkit 中，任何视觉元素都可以直接作为屏幕图像的载体。只需在背景（Background）属性中指定纹理贴图或 Sprite 即可。

你可以填充纯色背景或贴图来快速改变元素外观。这在界面线框原型阶段极为高效：运用对比鲜明的高饱和度对比色，能够清晰分辨各个嵌套盒子的物理边界，并直观洞察它们在容器形变时作出的响应。

![](media/image42.jpeg)
_在线框原型设计阶段，善用高对比度色块区分边界_

## 可变单位与固定测量单位

在 UI Builder 中，你将遇到四种用于定义元素间距与尺寸的度量单位：

- **Auto（自动）**：尺寸与定位的默认选项。布局系统根据父级与子级元素的内在几何数据综合自动计算数值。
- **Percentage（百分比，%）**：取值等同于父容器尺寸的相对百分比，并随父级 Width 和 Height 动态联动缩放。百分比在构建跨多屏幕长宽比的伸缩界面时提供了极佳的自适应弹性。
- **Pixels（像素，px）**：适用于需要刚性固定几何尺寸的场景。例如，设定关键小图标或微型字体的最小像素绝对边界，确保其在任何极端低分辨率下均不失真并始终清晰可读。
- **Initial（初始值）**：将该样式属性强制重置回 Unity 底层的原生默认样式规则，忽略当前应用的一切样式修饰。

![](media/image43.jpeg)
_默认尺寸设置以及分别以像素和百分比定义的尺寸形态示例_

若希望同时对整套 UI 界面施加全局统一的屏幕适配缩放规则，可以在 [Panel Settings](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-Runtime-Panel-Settings.html) 资产的 **Scale Mode（缩放模式）** 下进行配置：

- **Constant Pixel Size（恒定像素尺寸）**：无论屏幕分辨率多大，所有 UI 元素均保持绝对固定不变的物理像素尺寸。可以通过 Scale Factor 倍率参数进行整体缩放。
- **Constant Physical Size（恒定物理尺寸）**：使 UI 元素在不同屏幕上保持相同的实际毫米/英寸物理尺寸。系统基于参考 DPI（Reference DPI）进行缩放计算，当目标屏幕的真实 DPI 发生偏离时自动调整像素映射。
- **Scale with Screen Size（随屏幕尺寸缩放）**：UI 元素随屏幕实际分辨率动态拉伸缩放。**Screen Match Mode** 决定了缩放是优先参考宽度、参考高度还是按比例混合。**Reference Resolution（参考分辨率）** 奠定了 UI 设计的原型基准画板大小。当模式设为 **Match Width or Height** 时，通过 **Match** 权重滑动条控制系统是完全贴合屏幕宽度、完全贴合屏幕高度还是两者加权折衷。

![](media/image44.jpeg)
_在 UI Toolkit 的 Panel Settings 中，你可以找到与传统 Unity UI（uGUI Canvas Scaler）高度相似的屏幕自适应选项_

## UI Builder 中的属性覆盖

被手动更改过的属性在 Inspector 中会以加粗字体显示，且属性左侧会亮起一条白线（如下图所示）。这明确表明该属性正在覆盖默认值，或者正在覆盖关联 UXML 所引用的样式表（USS）选择器中的预设值。这种行为被称为“内联样式（Inline Styling）”。若某项属性不需要专门定制，最好将其保持在默认状态，从而让后续的全局修改更加清晰可控。若要将某项属性恢复为默认值，只需点击该属性区块右侧的三点菜单（⁝）并选择重置即可。

![](media/image45.jpeg)
_通过该菜单，你可以随时将修改过的属性恢复为默认值或还原为选择器中的原始样式_

## UXML 作为模板

UXML 文件具备类似于 Prefab的核心特性。例如，在一个背包系统中，你可能制作了一个包含物品图标与堆叠计数的 UXML 单元格布局，并需要在背包容器中成百上千次反复复用该单元。如果在任何 UXML 资产上点击右键，你可以选择将其创建为 Template（模板），随后不仅能在 Hierarchy 窗口中直接将其作为子项拖入其他视觉树中，亦可通过 C# 代码在运行时动态大量实例化。创建模板后，你可以在 Library 面板以及 Project 视图中直接检索到它。

![](media/image46.jpeg)

![](media/image47.jpeg)
_模板属于高度可复用的 UXML 片段，在 Library 面板的 Project 选项卡中开箱即用_

## 拓展资源

你可以通过以下精选权威资源进一步深造 Flexbox 布局原理。鉴于 Flexbox 与 Yoga 是 Web 和移动 App 开发领域的成熟工业界标准，互联网上拥有海量详实的技术文献：

- [UI Toolkit at runtime: Get the breakdown](https://blog.unity.com/technology/ui-toolkit-at-runtime-get-the-breakdown)
- [Yoga 官方技术文档](https://yogalayout.com/)
- [CSS-Tricks Flexbox 完全指南](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

# 样式

![](media/image49.png)
_直接在 UI Builder 中修改样式属性_

一旦利用视觉元素搭建完成了线框原型骨架，便可以开始对其施加视觉美化，或将排版参数沉淀抽取为可复用的样式规则。样式化（Styling）正是 UI Toolkit 大放异彩的绝对核心舞台。

为视觉元素赋予视觉样式，最推荐的正统方案是借助 [Unity 样式表（USS）](https://docs.unity3d.com/Manual/UIE-USS-Selectors.html) 文件（通过菜单 **Assets > Create > UI Toolkit > StyleSheet** 创建）。它们是 Unity 对应于 Web CSS 的等价实现，采用基于规则的格式规范。USS 为界面开发注入了无与伦比的灵活性，使得跨整个工程规模化复用样式并保持风格高度统一变得轻而易举。

USS 文件统筹定义了元素的尺寸、色彩、字体、间距、边框几何以及空间定位。

## USS 选择器

若尚未创建独立的 USS 文件，你在面板上进行的所有外观微调都将作为内联样式（Inline Styles）直接硬编码嵌入在 UXML 文件内部。虽然这些内联样式能直接改变当前特定视觉元素的外观，但它们完全无法在项目其他模块中复用。

例如，若游戏工程中包含上百个按钮，逐个手动调整每个按钮的内联样式将极其枯燥低效且极易出错。相反，你应该在 USS 中定义选择器。[USS 选择器](https://docs.unity3d.com/Manual/UIB-styling-ui-using-uss-selectors.html)赋予了 UI Builder 中的样式表同时向 UXML 资产中多个元素分发与统一应用样式的核心能力。

### 将现有内联样式提取转换为选择器

![](media/image50.png)
_内联样式在 Inspector 中作为覆盖项被标记_

点击 **Add Style Class to List（添加样式类至列表）** 按钮，输入类名（黄色文字，以点号“`.`”开头），即可将该元素当前的所有内联样式属性一次性打包转换为一个标准选择器。该选择器自此集中托管了这组样式属性，使你能够将其瞬间赋给项目中的其他按钮（或其他控件）。未来对该选择器的任何维护微调，都会自动同步映射至所有挂载了该类的元素上，极具工程可维护性。

![](media/image51.jpeg)
_将所有内联样式属性一键提取至选择器中_

若只需将某单个特定内联属性提取为新选择器，点击该属性右侧的垂直三点菜单 **(⁝)**，选择 **Extract Inlined Style to Selector / Add Class**，即可将单一属性独立抽离为选择器规则。

![](media/image52.jpeg)
_将单个属性的内联样式提取至新选择器_

### 创建新选择器

选择器会在视觉树中检索匹配所有符合指定查询准则的元素。UI Toolkit 随后会将样式规则广播应用到所有命中匹配的节点上。在 UI Builder 左上角的 **Add new selector...（添加新选择器...）** 输入框中键入名称即可创建：

![](media/image53.jpeg)
_创建新选择器时的 USS 选择器语法参考手册_

USS 选择器可以通过以下维度检索匹配视觉元素：

- **Element C# Type（元素 C# 类型选择器）**：依据底层 C# 类型进行匹配（如 `Button`、`Label`、`ListView` 等）。选择器名称直接对应于 Library 面板中可用的默认组件类型名，前方无需添加任何特殊符号，以白色文字呈现。例如，`Button` 选择器会自动对视觉树中所有 `Button` 类型的控件施加样式。
- **Name or ID（名称/ID 选择器）**：依据元素名称进行匹配。名称选择器以井号“`#`”为前缀，以蓝色文字呈现。例如，`#title` 会将样式施加到层级树中所有 `name` 属性为 `title` 的元素上。
  > [!NOTE]
  > 与 HTML 中 ID 必须全局唯一的刚性要求不同，UXML 的 name 属性并不强制要求唯一，因为 UI Toolkit 深度支持模板化嵌套复用，多个组件完全可以共享相同的局部名称与样式。
- **Style Class（样式类选择器）**：最为通用的可复用样式。通过将样式类名添加至元素的 Class List 属性中，即可应用于任意视觉元素。类选择器以点号“`.`”为前缀，以黄色文字呈现。例如，定义 `.smallFont` 类后，任何在 Class List 中包含了 `smallFont` 的控件都会自动套用这套排版。
- **Direct Child（直接子代选择器 `>`）**：在匹配规则之间加入“`>`”符号，则样式仅会作用于紧邻的第一层直接子元素。例如选择器 `#title > Label`，仅对 `#title` 容器内直接作为第一级子项的 `Label` 生效；位于更深层级或父级之外的 `Label` 将被完全忽略。
- **Child at Any Depth（后代选择器，空格分隔）**：使用空格连接多个匹配规则，此时无论子元素嵌套在多深的层级树拓扑中，只要处于指定父容器之内，均会命中并生效。
  > [!WARNING]
  > 尽量避免编写过于宽泛的选择器（尤其是以通配符 `*` 结尾或直接作用于 `.unity-button` 等 Unity 引擎内部默认类的高开销选择器）。深层复杂的后代选择器在评估庞大的视觉树时，会不可避免地导致样式重新计算变慢，损害运行效率。
- **Pseudo-class（伪类选择器 `:`）**：伪类允许你为处于不同交互状态下的视觉元素定义特化样式，例如鼠标悬停光标在其上方、或者元素获得输入焦点时的视觉变化。伪类以冒号“`:`”为修饰符挂接在既有选择器之后。
例如，选择器 `Button:focus` 会在该按钮获取焦点时触发专属样式。这使得伪类在提供操作即时反馈（如 Hover 变亮或聚焦描边）时极为强大。将伪类与 USS 过渡动画（USS Transitions）结合使用，能够以极简的代码呈现流畅自然的微动效交互体验。
你可以在[官方文档查阅完整伪类列表](https://docs.unity3d.com/Manual/UIE-USS-Selectors-Pseudo-Classes.html)。

若一个视觉元素同时命中了多个选择器，系统将依据[特异性（Specificity，即选择器权重优先级）](https://docs.unity3d.com/Manual/UIE-USS-Selectors.html#selector-specificity)规则裁决最终生效的样式。

USS 的特异性权重金字塔排序如下：

1. **Inline Styles（内联样式）**：直接在 UXML 或通过 C# 代码直接赋值给元素的样式具有至高无上的绝对最高优先级，无条件覆盖所有 USS 选择器。
2. **ID 选择器（`#id`）**：特异性最高的 USS 选择器，精准命中匹配特定名称的元素。
3. **Class 选择器（`.className`）**：作用于 Class List 中登记了该类名的元素。
4. **C# Type 选择器（如 `Button`、`Label`）**：通用基础选择器，作用于指定类型的所有元素。

举例而言：若某个元素既有内联样式，又命中了 `#title` ID 选择器，内联样式将取得决定权；同理，若同时命中了 Class 选择器与 Type 选择器，Class 选择器的样式将胜出覆盖。

在出现特异性完全相同（平局）的情况下，判定标准取决于选择器在 USS 样式表中的物理声明次序——**排在样式表更下方的选择器具有更高优先级**（就近后发制人）。

更多权重细节可参考[选择器优先级官方文档](https://docs.unity3d.com/Manual/UIE-USS-Selectors.html#determining-selector-precedence)。


> [!TIP]
> **提示：Hierarchy 窗口的附加信息与过滤**
>
> 点击 Hierarchy 窗口标题栏右侧的垂直三点菜单 **(⁝)**，可以进一步开启丰富的 UI 元素可视化与过滤功能。
> 
> ![](media/image54.jpeg)
> _在 Hierarchy 窗口中过滤不同的选择器_
>
> 勾选后，在 Hierarchy 窗口的元素 Type（类型）旁边会直接显示附加信息：例如 `#options-bar` 名称选择器与 `.options-bar` 样式类选择器都会清晰标注在节点旁。
>
> 你可能会注意到某些选择器以前缀 `.unity-` 开头。这些是引擎内置应用于所有基础控件的默认样式，你定义的任何自定义选择器都会自动覆盖这些默认样式值。

### 分配给元素的选择器列表

在 Inspector 中，你可以直观查看 Hierarchy 中当前选中元素所命中的全部选择器。列表最底部的选择器拥有最高优先级。展开折叠箭头即可详尽审查正在被改写的样式参数。

![](media/image55.jpeg)
_选中的视觉元素在 Inspector 中展示其匹配生效的全部选择器列表_

### 编辑选择器

当需要微调样式规则时，务必在 **StyleSheets** 面板中选中对应的 **Style Class（样式类）**，而非在 Hierarchy 中直接选中元素本身！否则，你的改动将直接沦为该特定元素的局部内联样式，而无法同步更新至样式类自身。

![](media/image56.jpeg)
_在 Inspector 中双击样式类，确保进入选择器编辑模式_

在 Inspector 中双击某项样式类，可以取消对元素的选中状态，并精准切换聚焦至该样式选择器本身。

与此前直接在 UXML 中调整内联参数类似，在 StyleSheets 面板中选中选择器后，你可以在 Inspector 中自由修改各项覆盖属性。有变动的字段同样会以加粗加白线高亮标识。若要撤销某项覆盖，点击字段右侧的垂直三点菜单（⁝）即可清空。

![](media/image57.jpeg)
_在 UI Builder 中编辑 USS 选择器_

借助极其丰富的排版属性，你可以彻底定制元素与字体的外观质感。UI Toolkit 提供了极其强大的原生程序化样式能力，很多时候能够直接取代自制美术 Sprite 切图。

UI Builder 支持通过参数直接为元素添加精致的实体轮廓线、圆角倒角、图像色彩滤镜以及边框描边，甚至能轻松实现立体斜角倒角（Bevel）浮雕质感，并支持定制专属的鼠标光标图腾。

![](media/image58.jpeg)
_UI Toolkit 提供了多项完全无需依赖额外贴图即可呈现的高级视觉特效_

### 样式覆盖

规则的存在正是为了被适度打破。无论为通用组件定义了多么完善的样式类，总会存在个别特殊差异。

例如，若游戏中有数百个按钮，但每个按钮中心承载的技能图标各不相同，你绝不需要为每个按钮单独建立一个新选择器——那将彻底违背样式复用的初衷。

相反，标准做法是将一套通用的按钮样式类分发赋予所有按钮，随后针对每个按钮的独特诉求做精准覆盖（例如，每个按钮仅单独覆盖自身的 **Background > Image** 属性绑定专属图标）。这些局部的个性化微调就是所谓的**内联样式属性（Inline style overrides）**。

> [!TIP]
> **提示：内联样式优先于选择器**
>
> 内联样式始终拥有高于选择器的绝对优先级。因此，如果应用了某个选择器后样式却迟迟没有按预期更新生效，建议优先检查该元素在 Inspector 中是否残留了任何局部的覆盖项（Overrides）。

### USS 变量

你可以创建 [USS 变量](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-USS-CustomProperties.html)（自定义属性），从而避免在不同属性间枯燥地重复硬编码相同的数值。一旦修改了某个 USS 变量的值，所有引用了该变量的 USS 属性都会瞬间全自动同步更新。在 Unity 6.1 中，开发者已可直接在 UI Builder 可视化编辑器内创建与管理这些变量。

![](media/image59.jpeg)
_在 Unity 6.1 的 UI Builder 中，支持在界面中直接可视创建与编辑 USS 变量_

![](media/image60.jpeg)
_在属性中引用变量而非直接输入固定数值_

你可以创建多种类型的 USS 变量：浮点数（float）、颜色（Color）、字符串（string）、资产引用（Asset reference，用于背景贴图等）、维度量纲（如像素 px、角度 deg、百分比 % 等）以及枚举值。USS 变量的作用域界定在选择器级别；你无法跨越并直接使用其他无关选择器内部定义的局部变量，但变量所属的选择器本身可以自由赋予任意数量的视觉元素。

## USS 过渡动画

为菜单界面赋予丝滑的过渡动效能够显著提升整款产品的视觉品质感与交互愉悦度。UI Toolkit 通过 Inspector 底部的 [Transition Animations（过渡动画）](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-Transitions.html) 配置项，使这一过程变得举重若轻。

只需精细配置属性名称（Property）、过渡时长（Duration）、缓动曲线（Easing）以及延迟时间（Delay），即可大功告成。配置完毕后，当运行时相关样式发生切换时，系统将全自动平滑插值过渡。

设想一个典型按钮在伪类之间的状态切换：在 `.green-button` 样式类上叠加上 `:hover` 悬停伪类。两种状态各自声明了不同的尺寸与色彩基调。

若要定义鼠标悬停进入时的平滑动态过渡，只需在 `.green-button:hover` 选择器底部的 Transition Animations 中开启配置。其最终呈现出的效果，便是一个能随着玩家光标进出而充满灵性伸缩呼吸的精美按钮。

![](media/image61.png)
_利用 Transition Animations 可以实现不同样式状态间的平滑动态插值_

Transition Animation 提供了以下可调节参数：

- **Property（目标属性）**：指定需要产生动态插值的样式字段。默认设置为 **all（全部）**，但你可以在下拉列表中精准圈定某个特定字段。在上述案例中，`:hover` 状态仅对 **Color** 与 **Transform** 产生动画插值。可查阅[官方支持动画属性完整参考列表](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-USS-Properties-Reference.html)。
- **Duration（持续时长）**：过渡生效的时间跨度，以秒（s）或毫秒（ms）为单位。为了让人眼捕捉到动效，数值必须大于 0。
- **Easing Function（缓动函数）**：缓动函数精确控制着动画随时间推移的变化速率节奏，用于模拟自然物理世界中的运动规律（如平滑加速、减速缓冲或弹性过冲）。借助缓动曲线，相较于匀速呆板的线性插值（Linear），动效将展现出极其优雅有机的生命力。

![](media/image62.png)
_可以使用 [easings.net 缓动函数备忘清单](https://easings.net/)直观预览各类经典数学运动曲线效果_

- **Delay（延迟时间）**：以秒或毫秒为单位，定义在触发状态切换后等待多久才正式启动过渡动画。
- **Add Transition（追加过渡）**：新状态下的不同样式属性完全支持独立定制动画策略，各自享有专属的 Duration、Delay 与缓动曲线。

点击 **Add Transition** 按钮可以级联链式串联多段过渡动画。这使得同时触发多个时间上交叠错落的复合过渡成为可能，让整体交互既细腻自然又告别机械感。

> [!TIP]
> **提示：过渡事件**
>
> 正在播放动画的视觉元素支持为其挂接[过渡事件](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-Transition-Events.html)的回调函数。这些事件可用于支持更高级的动效工作流，例如多段动画的时序编排（Sequencing）或循环播放（Looping）。
>
> 以下是常用过渡事件及其触发时机的说明：
>
> - [TransitionRunEvent](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/uielements/transitionrunevent)：当过渡动画被创建时触发。
> - [TransitionStartEvent](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.TransitionStartEvent.html)：当过渡的延迟阶段（Delay）结束、正式启动补间时触发。
> - [TransitionEndEvent](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.TransitionEndEvent.html)：当过渡动画播放完毕时触发。
> - [TransitionCancelEvent](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.TransitionCancelEvent.html)：当过渡动画中途被取消时触发。
>
> 欢迎查阅[官方文档](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-Transitions.html)深入了解 USS 过渡动画（USS transitions）。

对于常规视觉元素，这类动效完全不需要编写任何 C# 代码，因为伪类（`:active`、`:inactive`、`:hover` 等）本身即可挂接独立的 USS 选择器。只要伪类触发了样式的更迭，任何已注册的过渡动画便会自动开始绘制帧补间。例如：按钮在悬停时膨胀微缩、在点击按压时凹陷、或是界面弹窗伴随玩家操作淡入淡出。

需要说明的是，伪类是引擎底层预先定义好的系统状态，用户无法凭空自定义全新的专属伪类名称。

## 按需动态切换样式

对于游戏世界中发生的一切业务事件，你同样可以随时在 C# 代码中调用 [VisualElement API](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.VisualElement.html) 的方法来动态切换样式。例如，根据角色卡牌的不同稀有度（Rarity）换上对应的视觉风格，可以使用 `RemoveFromClassList` 与 `AddToClassList` 方法：

```csharp
if (character.rarity == RarityType.Legendary)
{
    visualElement.RemoveFromClassList("common");
    visualElement.AddToClassList("legendary");
}
```

此外，你还可以通过控制视觉元素的启用/禁用状态触发 `:active` 或 `:inactive` 伪类，从而在状态切换时自然播放预设好的 USS 过渡动画，以此优雅展现界面元素在激活与停用前后的状态变迁。

![](media/image63.jpeg)
_在《UI Toolkit Sample —— Dragon Crashers》的菜单栏按钮中，利用 PointerEventClick 指针点击事件动态触发预设的手动过渡效果_


> [!TIP]
> **提示：覆盖 Unity 引擎的内置默认选择器**
>
> 较为复杂的复合视觉元素（例如 Tab view 选项卡视图）由父元素与系统预定义的内置子项共同组合而成。当你向这些元素添加内容时，它们的行为遵循特定的内置规范，且其所采用的样式在 Inspector 中往往呈现为类似置灰、由 Unity 引擎内部生成的原生样式。若想覆盖其中的任何默认选择器，只需在正在使用的选择器列表中双击该选择器并生成一份副本，随后即可直接在你的样式表（USS）中自由编辑覆写。
>
> ![](media/image64.jpeg)

## 主题系统

若需要为游戏打造季节性限定版 UI（如万圣节、圣诞节主题），或者向玩家提供多种明暗配色方案，[主题样式表（Theme Style Sheets，即 TSS）](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-tss.html) 能极大简化这一管线。通过右键菜单 **Create > UI Toolkit > TSS theme file** 即可创建。

TSS 文件是行为表现类似于常规 USS 文件的资产实体。它们为定义属于你自己的整套定制主题提供了坚实的基础，由一系列 USS 选择器、属性覆盖以及 USS 变量集中构成。

![](media/image65.jpeg)
_万圣节主题 UI 元素示例：Halloween TSS 首先继承了 Unity 默认的运行时 TSS，随后为其叠加了字体与按钮维度的专属主题样式表_

主题继承（Inherited Themes）的机制意味着：如果新主题相较于原始基准主题缺失了某些特定选择器，系统将全自动向上平滑回退，沿用基准主题中声明的样式。这赋予了换肤工作极大的便利性。例如，你可以构建一套专门只替换字体的精简新主题，而将整套 UI 的其余排版属性（如主配色、间距内边距或边框）完好无损地交由底层的原始主题统一驱动。

这一架构在实现“浅色/深色（Light/Dark）模式切换”、个性化角色专属定制 HUD，或打造限时大型运营活动专属视觉包装时堪称利器。

![](media/image66.jpeg)
_本截图中呈现的万圣节主题 TSS 引用了 Halloween-buttons.uss，但由于其中并未包含按钮正在生效的 .button-accept 选择器，因此系统自动继承沿用了原始基准主题中的对应样式_

基于既有主题派生构建全新主题的标准标准工作流如下：

1. 创建一份新的 TSS 资产，配置其需要继承的基准主题，并关联该新 TSS 所使用的新 USS 样式文件。
2. 在 **UI Builder > StyleSheets** 中，点击 **Add Existing USS**，将新主题所需调用的 USS 文件载入进来。
3. 复制基准主题中需要被特化改写的选择器。
4. 将其粘贴到新主题所归属的 USS 文件中，右键点击并勾选 **Set as Active USS（设为活动 USS）**。
5. 在新 USS 中尽情编辑该选择器的各项定制参数。
6. 你可以在 UI Builder Viewport 顶部的下拉选单中，任意切换不同主题以实时审阅预览。

![](media/image67.jpeg)
_在 UI Builder Viewport 中自由选择需要实时应用预览的主题_

在游戏运行时，只需在 `Panel Settings` 资产的 Inspector 中的 **Theme Style Sheet** 字段里挂接上你的新主题，即可瞬间完成全游戏 UI 风格的一键无缝换肤。

# 命名规范

在 UI Toolkit 的日常开发中，我们频繁需要使用字符串标识符去查询匹配[视觉元素（Visual Elements）](https://docs.unity3d.com/Manual/UIE-VisualTree.html)与 USS 样式类。因此，推行一套严谨清晰的工程命名规范，能够从源头上大幅消灭低级 Bug，并显著改善代码的可读性与团队协同效率。

鉴于研发团队中的多位成员将共同协作维护同一个 UXML 与 USS 资产，对视觉元素与样式表制定标准化的命名法则至关重要。命名规范不仅能让 UI Builder 中的层级树始终保持井井有条，更能消除团队成员在编码约定与格式排版上的主观猜测，建立起高度一致、健康稳健的代码基线。

![](media/image69.png)
_视觉元素的 name 属性在 C# 代码中被用作查找并持有对象引用的关键锚点_

世上并不存在适用于所有场景的绝对银弹。团队应当根据项目特质挑选最顺手的规范。然而，尽可能向成熟的工业界公认标准看齐是通行的最佳实践。正因如此，对于视觉元素与样式表，我们强烈推荐采用 **BEM（Block Element Modifier，块-元素-修饰符）** 命名规范。BEM 在现代 Web 开发与 CSS 领域享有盛誉，而 UI Toolkit 的底层设计哲学正是脱胎于此。

通过规范的 BEM 命名，只需扫视一眼类名，开发者便能瞬间领悟该组件的职责功能、出场层级以及它与周边元素的从属关系。BEM 由三个核心语素依序串联而成：

`block-name__element-name--modifier-name`

例如：

`navbar-menu__shop-button--small`

类名的每个语素均由拉丁字母、数字或连字符（短横线 `-`）组成。请特别注意语素之间的连接符约定：语素之间通常采用双下划线 `__` 或双短横线 `--` 隔开。让我们深入拆解这三个核心构成要素：

- **Block（块，`block-name`）**：代表独立的顶级高阶功能组件，例如 `navbar-menu`（导航菜单）、`character-stats`（角色属性面板）——即布局中任何在语义上独立且具备完整业务含义的 UI 复合区块。若是完全不依附于特定模块的纯通用独立小部件（如全局通用按钮），则可直接省略块前缀，仅写作 `button--small`。
- **Element（元素，`element-name`）**：依附于 Block 之内、在语义上与父级块深度绑定的子部件。换言之，Element 脱离了其所属的 Block 便失去了存在的上下文意义。在上述例子中，`shop-button` 明确表明这是专属于 `navbar-menu` 导航栏内部的一处特化按钮。
  若你的自定义控件在构造函数中动态生成了若干子级节点，请务必为这些子项赋予带有父块归属的类名，例如 `my-block__first-child`、`my-block__other-child`。
- **Modifier（修饰符，`modifier-name`）**：用于精确标注 Block 或 Element 的某种特殊外观变体或瞬态状态。例如按钮被按下、文本框处于选中高亮状态，或者如上例所示，它是商城按钮的“紧凑微缩变体（small）”。这使得我们在无需复制代码的前提下，优雅适配各类细微样式分歧。

更多经典的 BEM 命名范例如下：

- `menu__button-home`
- `menu__button-shop`
- `navbar-menu__shop-button--small`
- `navbar-menu__shop-button--large`

BEM 类名具备卓越的“代码即文档”自解释性，使得团队成员在项目资产急剧膨胀时，依然能对复杂组件的骨架脉络了然于胸。在工程实践中，“可读性永远优于过度简短”：为了省去敲击两三个字母而牺牲清晰度是得不偿失的。

上述命名范式普遍采用短横线连字符（即 Kebab-case 烤肉串命名法），这与 CSS 世界的传统习惯完美契合。建议研发团队在项目立项之初就敲定统一的命名准则，并在后续的全生命周期开发中坚定不移地贯彻执行。

若想进一步探究 CSS 命名哲学，可参阅 [freeCodeCamp 经典技术专访](https://www.freecodecamp.org/news/css-naming-conventions-that-will-save-you-hours-of-debugging-35cea737d849/) 以及 [UI Toolkit 官方样式表编写指南](https://docs.unity3d.com/Manual/UIE-USS-WritingStyleSheets.html)。

> [!TIP]
> **提示：UI Toolkit 中的工程命名建议**
>
> 以下是确保命名清晰高效的实用建议：
>
> - **保持命名简短且表意明确（杜绝歧义）**：确保名称精炼紧凑，同时具备充分的描述性以传达其在 UI 中的职责与定位。
> - **通过命名突出角色功能与从属关系**：例如使用 `inventory__slot--equipped` 而非 `inventory__button--equipped`。如果追加 `Button` 或 `Label` 等类型名并不能增进理解，建议果断省略控件类型后缀。
> - **避免使用可能频繁变更的属性/修饰符**：例如在配色方案尚未最终敲定时，优先使用语义化的 `button--quit`（退出按钮），而非面向具体表现的 `button--red`（红色按钮）。采用语义化命名而非呈现式命名，能确保即使视觉细节发生翻新重构，类名依然保持高度契合。
> - **将规范延伸至美术资产**：例如将与 UI Toolkit 界面关联的 Sprite、贴图等美术资产纳入统一的命名体系。代码与资产之间的一致性命名有助于维持清晰的对应映射关系，极大改善整个项目的资产组织秩序。
> - **跨项目复用时添加专属前缀**：如果计划在其他项目或公共库中复用该组件，考虑为类名添加统一前缀，以防与目标项目既有的用户类名发生命名碰撞。命名空间或前缀策略在集成外部工程或第三方库时能有效避免冲突。
> - **在构造函数中通过 `AddToClassList()` 挂载 USS 类**：在自定义控件的构造函数中调用 `AddToClassList()` 将关键 USS 类名动态注入实例。这一方法确保元素在完成实例化的第一时间便已绑定所需样式，保持 UI 代码的高度严谨与整洁。

> [!NOTE]
> **拓展阅读：创建 C# 代码样式指南**
>
> 如果你或你的团队希望进一步规范关键编码实践以提升项目的可扩展性，欢迎阅读 Unity 免费电子书[*《创建 C# 代码样式指南——编写更简洁的可扩展代码》（Create a C# style guide: Write cleaner code that scales）*](Create%20a%20C%23%20style%20guide%20Write%20cleaner%20code%20that%20scales/Translated/Create%20a%20C%23%20style%20guide%20Write%20cleaner%20code%20that%20scales.md)，按需借助该指南建立标准化的代码风格与命名规约。
> ![](media/image70.jpeg)
>
> [下载电子书](https://unity.com/resources/c-sharp-style-guide-unity-6)


# 文本

UI Toolkit 采用了 **TextCore** 文本渲染技术。该技术最早脱胎自 Unity 经典文本系统 **[TextMeshPro](https://docs.unity3d.com/Packages/com.unity.ugui%403.0/manual/TextMeshPro/index.html)**（即传统 Unity UI 系统中所广泛采用的核心方案）。TextCore 带来了高度专业的文字排版与样式修饰能力，无论面对何种字号磅数或屏幕分辨率，均能输出极为锐利纯净的字体边缘。它充分挖掘了 **[SDF（Signed Distance Field，有向距离场）](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-font-asset.html)** 矢量字形渲染的潜能，使得字体在经受极端的空间透视变换或巨大倍率放大时，依然能保持令人惊叹的锐利度而毫无马赛克锯齿。关于 TextCore 不同渲染模式的技术细节，可参阅[官方文档](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-font-asset.html)。

接下来，让我们深入探索各类字体资产的具体用法与适用场景。

## 源字体文件

最通用的字体格式（**TTF** 与 **OTF** 文件）必须预先转换为 **字体资产（Font Asset）**，方可在 Unity 项目中正常使用。字体资产是 Unity 特有的专用资源，封装了渲染字体所需的全套数据，包括字符字形（Glyphs）、字体度量信息（Font Metrics）以及字号、字重与字形样式等渲染配置。导入源文件后，Inspector 会显示该字体家族及其关联渲染选项的详尽信息。

![](media/image72.jpeg)
_导入选项中的许多参数是传统 Unity UI 旧版文本系统的历史残留物，计划在未来版本中彻底移除。目前主要使用 Rendering Mode、Character 以及 Include Font Data 来生成字体资产_

若要生成对应的字体资产，在 Project 视图中选中源字体文件，右键点击资产菜单，通过 **Create > Text Core > Font Asset > SDF** 即可一键生成（如果 SDF 是你偏好的渲染模式）。

![](media/image73.jpeg)
_不同的 UI 系统使用各自专属的字体资产类型_

## 字体资产设置

完成源字体文件的转换后，选中新生成的字体资产，Inspector 将展开用于完全掌控字体生成的各项配置。让我们梳理其中的核心选项（更多细节可参阅[官方文档](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-font-asset.html)）：

- **Face Info（字形外观信息）**：包含字体的间距与缩放控制参数。若原始字体存在排版瑕疵，可在此灵活微调以适配应用程序。
- **Generation Settings（生成设置）**：关键生成参数，涵盖源字体引用、当源字体包含多种变体时指定采用哪套字面、图集填充模式（Atlas Population Mode）以及渲染模式（Render Mode）。
- **Atlas and Material（图集与材质球）**：定义自动生成的材质球与纹理；指定图集是静态烘焙还是动态扩容，渲染模式采用位图还是 SDF；在支持庞大字符集的多语言本地化场景下，可精细调控生成的图集尺寸。
- **Font Weights（字重模拟）**：当源字体缺失粗体或细体变体时，用于程序化模拟不同的字重级别。
- **Fallback Font Asset（后备字体资产）**：配置后备回退字体链，当当前字体资产缺失某个特殊文字字符或符号字形时，系统自动无缝调用后备字体补全。
- **Character and Glyph Tables（字符与字形映射表）**：字体资产中收录的所有字符与字形的详尽清单。
- **Ligature Table（连字表）**：用于为特定字符连缀组合定义专用连字字形（优化排版可读性与自然视觉流畅度）。
- **Glyph Adjustments（字形微调）**：针对单个字符或字形配置专属的偏移微调规则。

![](media/image74.png)
_源字体与图集大小直接关系到安装包体积：左侧为仅包含基础 ASCII 字符的轻量图集，右侧为容纳完整 Unicode 庞大字符集的完整图集_

在 Inspector 顶部选中字体资产时，点击 **Update Atlas Texture** 下方的 **[Font Asset Creator（字体资产生成器）](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-font-creator-properties.html)** 按钮，即可打开专属可视化工具，全面配置与烘焙图集属性。

> [!TIP]
> **提示：字符内边距与图集分辨率**
>
> **字体纹理**中的字符之间需要保留一定的内边距（Padding，以像素为单位），以便渲染管线能够彼此独立隔离采样。此外，Padding 还为 SDF（有向距离场）渐变留出了充足的计算缓冲空间——Padding 数值越大，边缘渐变过渡越平滑，从而支持超高质量的抗锯齿渲染以及厚实的文字描边等高级视觉特效。
>
> 如果仅需使用基础 **ASCII** 字符集，对于绝大多数英文字体而言，512 × 512 的图集分辨率搭配 5 像素的 Padding 足以胜任。包含更多繁复字符的字体可能需要更大的图集分辨率或多张图集。通常建议将 Padding 大小保持在与采样尺寸（Sampling Size）大致 1:10 的比例。

### 字体资产变体

若希望微调行距度量而不额外烘焙新的字体图集贴图，可以通过菜单 **Create > Text Core > Font Asset Variant** 创建字体资产变体。该变体能够承载一套独立的文本排版度量基准。

变体维护自身专属的 [Face Info](https://docs.unity3d.com/Packages/com.unity.textmeshpro%404.0/manual/FontAssetsProperties.html) 设置（如行高 Line Height 与下标 Subscript 物理位置），但底层始终共享引用原始母体字体的同一张纹理图集。因此，它能在实现个性化排版表现的同时，实现完全零额外显存纹理开销。

## 富文本

[富文本标签（Rich text tags）](https://docs.unity3d.com/Packages/com.unity.textmeshpro%404.0/manual/RichText.html) 允许通过在文本字符串内部嵌入格式化标记，直接动态改变文字的外观样式与局部排版。富文本标签在 C# 代码与 UI Builder 中的视觉元素中均完全通用。借助这些标签，可以在运行时实现精细的局部文本格式化，例如动态定制玩家昵称的高亮色彩。

富文本标签能在无需修改底层控件样式表的前提下，改变文本的色彩倾向或局部对齐。这一特性在构建 NPC 对话系统或在长文本中醒目标注核心游戏提示时不可或缺。

在 UI Builder 中展开 **Extra Settings** 并勾选激活富文本特性，Viewport 即可正确解析并渲染标签语法。例如，夹在 `<b>` 与 `</b>` 闭合标签之间的文字将以粗体醒目显示。

![](media/image75.png)
_在 UI Builder 中开启富文本标签支持，使标记语法即时驱动文字排版呈现_

查阅[富文本标签官方完整语法手册](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-rich-text-tags.html)以获取全部可用参数。

### 渐变色

[色彩渐变（Gradients）](https://docs.unity3d.com/Manual/UIE-color-gradient.html) 为界面注入了丰富的艺术张力；在 UI Toolkit 中，可以通过 `<gradient>` 标签轻松应用。创建并使用渐变的步骤如下：

![](media/image76.jpeg)

1. 通过菜单 **Create > Text Core > Gradient Color** 创建渐变色资产。务必将该文件保存在工程的 **Assets/Resources** 目录或其任意子文件夹下。
2. 创建一份由 Panel Settings 关联引用的 [Text Settings 资产](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-text-setting-asset.html)。在资产 Inspector 中定位到 Color Gradient Presets 字段，指定存放该资产的 Resources 相对路径。
3. 在 UI Builder 文本框中键入如下富文本标签：
   ```xml
   <color=white><gradient="testColorGradient">Gradient Test</gradient></color>
   ```
4. 此处的 `<color=white>` 标签将文字底色复位为纯白，确保渐变色彩能够按预期精准着色叠加；而引用的渐变标识符必须与第 1 步中创建的资产名称完全一致。同时确保已勾选启用 **Rich Text**。
5. 你可以在 UI Builder Viewport 或 Game 视图中即时看到绚丽的渐变字效生效。

### Sprite 资产与表情符号

你可以借助富文本标签将表情符号或微缩图标直接混排在正文文本中。为此，需要使用与 Gradient 资产类似的 [Sprite 资产](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-sprite.html)。

导入多个图标 Sprite 时，应将其打包进单张图集中以优化 Draw Call。确保 Sprite Atlas 的物理分辨率与目标发布平台深度匹配。

![](media/image77.png)
_Sprite 资产最广泛的落地场景，是将表情符号 Emoji 或快捷操作图标无缝嵌入文本流中_

标准导入配置步骤如下：

1. 导入包含表情符号或操作按键图标的散图或 PSD 源文件。
2. 将整张贴图切片为多个子 Sprite；若采用[图形与字体资产准备章节](#图形与字体资产准备)所介绍的 PSD 导入方案，系统会自动识别图层而无需手动划框切片。随后基于该图集文件生成 **Sprite Asset**（在 Project 视图中选中后点击 **Create > Text Core > Sprite Asset**）。务必确保资产保存在 `Assets/Resources` 及其子目录下。
3. 你可以在 Inspector 中调整 Face Info 并个性化微调该新 Sprite 资产中每个“字形（Glyph）”的外观与代号。此处的微调将局部覆盖字体资产原有的默认排版设定。
   > [!NOTE]
   > 在此上下文中，点击 **Update Sprite Asset** 按钮可使 Sprite 资产即时同步 Sprite Editor 中的最新切片改动。

要在 UI Toolkit 中调用该表情图集资产，需配置与渐变色相同的关联链路：

1. 从场景 GameObject 上的 **UI Document** 组件中定位到关联的 **Panel Settings**。
2. 双击打开其中挂接的 **Text Settings** 资产（若尚未挂载，新建一个并关联）。
3. 在 Text Settings Inspector 中，使用文件浏览器将 **Sprite Asset** 赋予引用插槽。保存并进入 Play 播放模式使全局配置正式装载生效。
4. 在文本框中使用富文本标签（如 `<sprite index=0>` 或 `<sprite name="icon_name">`）即可嵌入图腾。混排嵌入的图标 Sprite 同样会忠实继承并响应其他富文本标签。

![](media/image78.jpeg)
_使用[富文本标签](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/RichText.html)在 UI Toolkit 文本字段中添加 Sprite 资产：请务必确保已勾选顶部的 **Enable Rich Text** 开关_


> [!TIP]
> **最佳实践：直接调用移动操作系统的原生 Emoji 字体**  
> 若针对特定的移动运行时平台（如 iOS 或 Android），你可以直接调用移动操作系统内置的原生系统级 Emoji 字体，而完全无需在 Unity 安装包中内嵌体积庞大的表情字符图集。这能显著精简安装包体积，避免在包内打包海量复杂的字符位图。此外，将原生系统字体配置在 Text Settings 的 Global Fallbacks（全局后备字体链）中也是极具工业价值的工程选择。
> ![](media/image79.jpeg)
>
> 在项目中使用操作系统原生 Emoji 表情字体的具体操作步骤如下：
>
> 1. **基于目标系统字体创建字体资产**：在 iOS 上该字体为 Apple Emoji（本示例中所采用），而在 Android 上则为 Noto Color Emoji（目前仅支持 COLRv0）。请确保创建的字体资产类型为 **Color**，随后将图集填充模式（Atlas Population Mode）设置为 **Dynamic OS**——该模式无需在你的资产中内置源字体，从而极大节省包体空间。
> 2. **勾选构建清理选项**：确保在字体资产 Inspector 中勾选 **Clean Dynamic Data On Build（构建时清理动态数据）**。
> 3. **录入目标 Emoji 表情**：在 UI Builder 中启用 **Parse Escape Sequences（解析转义序列）**，随后直接通过 macOS 或 Windows 自带的 Emoji 软键盘录入目标表情，亦或以 UTF 转义格式键入（例如笑脸表情可键入为 `\U0001F601`）。你可以在字体资产的 Character Table（字符表）中直观检索各 Emoji 的 UTF 编码。
> 4. **验证真机渲染表现**：在 macOS 或移动设备上运行构建包，文本将依据操作系统的原生字体精准渲染呈现对应的彩墨 Emoji。
> 5. **体积验证优势**：在测试工程中可以清晰观察到，最终打包**构建体积**远小于引入独立 Emoji 字体文件时的包体，确凿证明了源字体未被重复内嵌打包，同时又能完美调用系统原生字形渲染绚丽的表情图腾。

### 文本样式表

如果游戏项目中涉及极其庞大的剧情文本量，强烈建议创建一套[文本样式表（Text Style Sheets）](https://docs.unity3d.com/Packages/com.unity.textmeshpro%404.0/manual/StyleSheets.html)进行统筹管控。这允许你通过简单的 `<style>` 富文本标签直接批量应用复合样式。通过右键菜单 **Create > Text Core > Text Stylesheet** 即可创建。

![](media/image80.jpeg)
_高度可复用的 Text Style Sheet 文本样式表_

引入文本样式表的核心优势：

- 单个自定义样式可以同时打包开闭标签，并预置前置与后置装饰文本。
- 维护升级极其优雅便捷：集中修改样式表即可实现全局文本的瞬间批量同步，彻底告别在成百上千处文案中手动排查修改富文本标签的灾难。
- 大幅精简文本文档的排版噪点。在正文中只需声明单个 `<style="style_name">` 即可直接拉起一整套华丽的排版组合。
- 在样式表中维护单处定义远比在策划文案表格中手工拼写多重嵌套标签更加稳健可靠，杜绝人为拼写疏漏。

# 数据绑定

用户界面是玩家与驱动应用程序底层数据之间的生命纽带。它是玩家直观感知、触摸并与游戏内部状态及业务逻辑产生交互的核心窗口。

玩家在屏幕上看到的绝非冰冷抽象的代码变量——他们看到的是动态起伏的生命值血条；他们不会直接阅读物品列表数组，而是通过兼具视觉与操作感的背包界面拖拽道具。UI 表现层与其底层数据结构之间的交互模式，将深刻塑造你的工程架构。

## 映射游戏底层数据的 UI 呈现

下图展示了《UI Toolkit Sample —— Dragon Crashers》中的角色属性窗口。该界面直观呈现了一款经典 RPG 游戏的核心数值资产。

**View（视图）** 代表 UI 界面本身——即玩家直接进行视觉交互的显性部分。标签页容器层次分明地规整了角色的各项能力，提供顺滑清晰的导航浏览体验。

![](media/image82.png)
_角色属性窗口直观呈现游戏底层业务数据_

在幕后，真实的游戏数值驻留在底层数据模型（Model）中，例如通过 ScriptableObject 资产持久化存储每位英雄角色的基础数值。

![](media/image83.png)
_ScriptableObject 资产承载并管理角色的底层数据_

视图（View）与数据模型（Model）之间的[关注点分离（Separation of Concerns）](https://en.wikipedia.org/wiki/Separation_of_concerns)是软件工程与 UI 架构的核心准则。将纯粹的视觉交互与底层数据模型彻底解耦，能使代码具备极高的伸缩性、可复用性与易维护性。

然而，一旦解耦，如何将模型精准投射至视图便需要某种数据同步机制。传统做法通常依赖直接赋值或观察者事件系统：当数据变化时，事件监听器手动更新 UI 控件。这种方案虽然直观，但在大型项目中往往会引入大量高度机械、重复累赘的样板胶水代码（Boilerplate code）。

随着游戏体量急剧膨胀，这套事件网状系统会变得盘根错节且难以维护。每新增一个 UI 控件或数据字段，往往意味着必须编写一整套额外的监听回调或刷新逻辑。这会让业务脚本充斥着大量的胶水代码，严重恶化代码的可读性与健壮性。

## 走进运行时数据绑定

Unity 6 引入的全新运行时数据绑定（Runtime Data Binding）系统为解决这一架构痛点提供了极具现代化工业水准的优雅方案。它将应用程序的数据模型与 UI 元素直接双向链接，确保任何一端的变动都能自动、平滑地实时映射反映到另一端。

这套体系与经典的 [MVVM（Model-View-ViewModel，模型-视图-视图模型）](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel) 架构一脉相承：在视图与模型之间架设起一层专注于展现逻辑的中间适配层（ViewModel 作为中介协调者，将原始模型数据转换为专为 UI 呈现量身定制的形态）。

想深入探索 MVVM 架构以及更多前沿设计模式，可进一步研读本系列的另一本专业译本 [*《使用设计模式和 SOLID 原则提升您的编码水平》*](Level%20up%20your%20code%20with%20design%20patterns%20and%20SOLID/Translated/Level%20up%20your%20code%20with%20design%20patterns%20and%20SOLID.md)。

![](media/image84.jpeg)
_MVVM 架构核心示意图（来源：Wikipedia）_

在数据绑定体系下，生命值进度条可以全自动绑定展示玩家的实时血量，或者积分文本标签可以在数值变动时自动刷新，期间完全无需编写额外的手工事件分发或轮询代码。大幅精简了数据同步胶水代码后，项目的工程可扩展性将迈上全新的台阶。

接下来，让我们通过具体案例全面领略 UI Toolkit 运行时数据绑定的强大威力。

## 数据绑定核心概念

Unity 6 运行时数据绑定系统为连接 UI 元素与业务数据建立了标准化的契约。若要将某个视觉元素的属性与数据源相连，系统会创建一份 [DataBinding](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.DataBinding.html) 实例。

这里有三个核心基石概念：

- [Data Source（数据源）](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.DataBinding-dataSource.html)：承载着具体业务数据的源对象。
- [Data Source Path（数据源路径）](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.DataBinding-dataSourcePath.html)：精准指向数据源对象内部需要与 UI 建立通信的具体字段或属性路径。
- [Binding Mode（绑定模式）](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-runtime-binding-mode-update.html)：精确把控数据在数据源与 UI 界面之间的流向策略（如单向流动或双向同步）。

这些组件彼此协同，共同构建起坚固的数据绑定桥梁。

## 准备数据源

[数据源（Data Source）](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.DataBinding-dataSource.html) 是存储业务数据的实体对象。任何纯 C# 对象均可担当数据源，包括 ScriptableObject、MonoBehaviour，甚至普通纯 C# 类或结构体（Struct）。采用 Struct 结构体作为数据源能带来极其轻量级的内存分配，显著降低垃圾回收（GC）开销并提振性能。数据绑定既支持在 C# 代码中动态配置，亦可在 Inspector 中直观可视绑定。

在官方演示工程中，广泛采用了 ScriptableObject 作为数据源，因其在 Unity Inspector 中具备开箱即用的序列化与可编辑特性。

### 使用 `[CreateProperty]` 特性暴露属性

为了将字段安全暴露给绑定系统，UI Toolkit 深度依赖由 [Unity Properties](https://docs.unity3d.com/6000.0/Documentation/Manual/properties.html) 模块自动生成的[属性包（Property Bags）](https://docs.unity3d.com/6000.0/Documentation/Manual/property-bags.html)。它们规范了数据源内部哪些属性被授权供 UI 绑定系统安全读写访问。

若要将某项 C# 属性纳入绑定系统，请为其显式标记 [[CreateProperty]](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Unity.Properties.CreatePropertyAttribute.html) 特性。以下是行业标准的规范写法模式：

```csharp
[SerializeField, DontCreateProperty] int m_Value;

[CreateProperty] 
public int Value
{
    get => m_Value;
    set => m_Value = value;
}
```

在上述范例中，私有字段 `m_Value` 标记了 `[SerializeField]` 以便在 Inspector 中持久化序列化，但同时被附加了 `[DontCreateProperty]` 特性，防止其被冗余暴露至绑定系统。

与此相对，公开属性 `Value` 则显式贴上了 `[CreateProperty]` 标签，使其正式被绑定系统检索纳管。这种清晰的职责划分在数据模型与 UI 表现层之间建立了安全规范的数据通路。

> [!TIP]
> 运行时数据绑定使用[属性包](https://docs.unity3d.com/6000.0/Documentation/Manual/property-bags.html)来高效遍历和操作类型的数据。默认情况下，Unity 会在首次访问某个类型时通过反射生成属性包，这会带来少量的运行时开销。
>
> 为避免这种开销，请在定义属性时使用 `[CreateProperty]` 特性。这会在编译时生成绑定代码，从而消除对运行时反射的需求并降低性能开销。

### 数据源与数据路径实战

数据源准备就绪后，便可与 UI 建立实质性绑定。[数据源路径（Data Source Path）](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.DataBinding-dataSourcePath.html) 用于精确指定数据源内部需要与特定 UI 控件相链接的成员名称。例如，若数据源包含一个名为 `Health` 的属性，路径将直接指向该名称。让我们观察其在工程中的实际落地：

**在 UI Builder 中进行可视化绑定：**  
在 Hierarchy 树中选中目标视觉元素，切换至 Inspector，在属性右侧的三点选项菜单 **(⁝)** 中点击 **Add Binding（添加绑定）**。

![](media/image85.jpeg)
_在 Inspector 中为控件添加数据绑定_

随后，在 **Data Source** 字段指定数据源对象（例如一份 `PlayerDataSO` ScriptableObject 资产），并在 **Data Source Path** 中准确填入属性名（如 `CurrentHealth`）。

![](media/image86.jpeg)
_在 UI Builder 中指定 Data Source 与 Data Source Path_

此时系统生成的底层 UXML 结构如下：

```xml
<Bindings>
    <ui:DataBinding property="text" data-source-path="Health" />
</Bindings>
```

**在 C# 代码中进行编程式绑定：**  
在业务脚本中实例化或持有数据源对象（如 ScriptableObject），将其赋给根元素的 `dataSource` 属性，并利用 `PropertyPath` 指定绑定的目标字段。

```csharp
var label = new Label();
var playerData = ScriptableObject.CreateInstance<PlayerDataSO>();
playerData.Health = 100;

label.SetBinding("text", new DataBinding()
{
    dataSource = playerData,
    dataSourcePath = new PropertyPath(nameof(PlayerDataSO.Health)),
});
```

为同一个 UI 元素配置多处数据绑定可能会引发逻辑覆盖与竞争冲突。为确保架构清晰：
- **UI Builder / UXML 绑定**：适合用于无需在运行时动态切换数据源的静态默认排版场景。
- **C# 代码绑定**：适合在游戏玩法进行过程中数据源需要动态换入换出、或逻辑高度复杂的动态更新场景。

此外，你完全可以在 UI Builder/UXML 中预置尚未解析的数据路径占位符，并在游戏运行时动态接入真实数据源。后文关于[“未决数据绑定工作流”](#未决数据绑定工作流)将对此展开深入拆解。

### 数据源的层级继承特性

除非显式为子项覆写分配新的数据源，否则视觉元素将全自动无条件继承其父容器所持有的数据源。例如，只要在根元素（Root Element）上绑定了数据源，整个视觉树下的所有子节点在默认状态下都能直接共享并访问该数据源。下图清晰展示了这一层级树继承机制：

![](media/image87.png)
_子级元素既可无缝继承父级数据源，亦可根据业务需要进行精准独立覆盖_

在 UI Builder 中，子元素的 Data Source 输入框会自动预填父级的数据源名称，但你可以随时在需要时将其手动覆盖换入专属的特定数据源。

在 C# 代码中同样遵循完全一致的继承逻辑：

```csharp
var root = new VisualElement();
var parentData = ScriptableObject.CreateInstance<PlayerDataSO>();
parentData.Health = 100;

// 为根元素指定数据源
root.dataSource = parentData;

var child = new VisualElement();
var childData = ScriptableObject.CreateInstance<PlayerDataSO>();
childData.Health = 50;

// 覆盖子元素继承的数据源，赋予专属的独立数据模型
child.dataSource = childData;

root.Add(child);
```

在此范例中，子元素成功覆盖了父级的上下文，拥有了完全独立的专属数据源。

## 绑定模式

[绑定模式（Binding modes）](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-runtime-binding-mode-update.html) 严密管控着数据在底层数据源与前端 UI 界面之间的单向或双向流动规则。

![](media/image88.jpeg)
_UI Builder 中的绑定模式设置使你能够精准把控数据流向_

在 UI Builder 与 C# API 中均支持以下四种绑定模式：

- **TwoWay（双向绑定，默认模式）**：数据的变动实现端到端对称同步：数据源变化会瞬间推送到 UI，玩家在 UI 上的交互修改（如滑动滑块或输入文字）也会实时反向写入更新数据源。适用于滑块 Slider、输入框 TextField 等玩家可直接编辑交互的输入型控件。
- **ToTarget（单向至目标）**：数据仅严格单向从数据源流向前端 UI。适用于只读型展示控件（如血条、金币计数器、状态标签等）。
- **ToSource（单向至源端）**：数据仅从 UI 单向写入回传至数据源。适用于无需展示初始值、仅用作向系统提交指令的纯输入型场景。
- **ToTargetOnce（仅单次推送至目标）**：在初次绑定建立瞬间将数据从源端推送至 UI 一次，此后数据源发生任何变动均不再追踪同步。适合静态固化文本展示。

### 实战示例：为生命值血条建立数据绑定

让我们通过一个极具实战价值的案例，观察 UI Toolkit 基础数据绑定的落地全貌。在演示场景中，有一个根据玩家当前生命值实时动态伸缩与变色的血条控件。

> [!NOTE]
> **演示工程场景：QuizU 中的数据绑定示例**
>
> 你可以在 QuizU 示例项目中附带的 **Data Binding** 实操演示中找到以下完整示例。
>
> 若要在运行时进入该场景，可在启动后导航至主菜单并选择 **Demos > Data Binding**；或者在禁用引导加载器（**Quiz > Don't Load Bootstrap Scene on Play**）后，直接打开并加载 **DataBindingDemo** 场景。

Demo 场景中分别提供了两套血条实现：一套完全在 UI Builder 中以可视化 UXML 方式搭建，另一套则完全由 C# 代码纯代码驱动绑定。

![](media/image89.jpeg)
_直观反映玩家生命体征的血条 UI_

### 准备底层数据源

示例工程中的玩家数据与角色属性均统筹存储在 `PlayerDataSO`（一个继承自 ScriptableObject 的资产类）中。该类中所有需要向 UI 暴露的属性均被标注了 `[CreateProperty]` 特性：

```csharp
using System;
using Unity.Properties;
using UnityEngine;
using UnityEngine.UIElements;

[CreateAssetMenu(fileName = "PlayerDataSO", menuName = "Demos/Player_Data")]
public class PlayerDataSO : ScriptableObject
{
    [CreateProperty] public string PlayerName => m_PlayerName;
    [CreateProperty] public int CurrentHealth => Mathf.Clamp(m_CurrentHealth, 0, m_MaximumHealth);
    [CreateProperty] public int MaximumHealth => m_MaximumHealth;

    [SerializeField] string m_PlayerName;
    [SerializeField] int m_MaximumHealth = 100;
    [SerializeField, Range(0, k_MaxHealthRange)] int m_CurrentHealth = 100;

    const int k_MaxHealthRange = 200;
}
```

UI 界面通过精准指定数据路径（如 `PlayerName`、`CurrentHealth` 与 `MaximumHealth`），将底层数据实时映射为屏幕上的生动像素。

![](media/image90.jpeg)
_作为数据源承载血量数值的 PlayerDataSO ScriptableObject 资产_

## 在 UI Builder / UXML 中配置数据绑定

UI Builder 为将 UI 元素绑定至数据源提供了所见即所得的可视化工作区。这对于习惯视觉设计的 UI 美术师而言堪称福音，同时其实时反馈机制对于刚接触数据绑定的初学者也是极佳的学习途径。

在演示场景中，1 号玩家的血条数据绑定完全是在 UI Builder 中完成的：

- **选中根元素**：在 Hierarchy 层级树中选中容纳整个血条的父级根容器（在示例中为顶层的 `demo_container-uxml` 元素）。
- **指派全局数据源**：在 Inspector 的 Data Binding 区块中，将 Data Source 绑定至具体的 `PlayerDataSO` ScriptableObject 资产。此操作为根容器赋予了数据源，并全自动级联渗透继承给其所有子节点。
- **映射数据源路径**：针对各个子控件分别指定数据路径，建立与 ScriptableObject 对应属性的专有链接（如 `PlayerDataSO.PlayerName`）。

![](media/image91.jpeg)
_基础血条结构外观_

一旦根节点装载了数据源，所有子元素即可将该数据源作为默认选项，只需在各自面板中正确敲入对应的数据字段名即可。下表清晰罗列了 UI 控件属性与 ScriptableObject 数据模型之间的精准绑定关系：

| UI 元素类名 | UI 目标属性 | 绑定的数据源属性 | 功能说明 |
|:---|:---|:---|:---|
| `health-bar__player-name` | `text` | `PlayerName` | 动态呈现玩家昵称 |
| `health-bar__current-health` | `text` | `CurrentHealth` | 动态呈现当前生命值数值 |
| `health-bar__max-health` | `text` | `MaximumHealth` | 动态呈现最大生命值上限 |
| `health-bar__progress` | `style.width` | `Progress` | 动态拉伸血条进度条的像素/百分比宽度 |

绑定链路配置完毕后，血条便能瞬间实时响应数值变化，其文字标签与进度条长度均随底层生命值动态平滑刷新。

在运行时更换数据源极其轻松——只需在 Inspector 或代码中为根节点换上一份全新的 ScriptableObject 实例，所有子级绑定链路将完好无损地瞬间无缝映射呈现全新角色的一切数值。

![](media/image92.jpeg)
_动态替换数据源对象，整套 UI 数据绑定即可瞬间自动刷新呈现_

当在 UI Builder 中完成绑定配置后，系统会自动在底层的 UXML 文件中生成 `<Bindings>` 代码块。

以下是为昵称标签的 `text` 属性绑定 `PlayerName` 字段时生成的标准 UXML 片段（为便于阅读已省略部分样式类名）：

```xml
<ui:Label text="Placeholder" name="health-bar__player-name" class="health-bar__player-name">
    <Bindings>
        <ui:DataBinding property="text" data-source-path="PlayerName" binding-mode="ToTarget" />
    </Bindings>
</ui:Label>
```

熟练的资深开发者完全可以直接在 IDE 中手工手写上述 UXML 代码。对于包含海量控件绑定的工业级复杂界面，手写 UXML 不仅操控更为精密，更能大幅提升批量生产效率，且为 Git 等版本控制系统提供了极其干净明晰的代码 Diff 差异，大幅化解多人协作时的合并冲突（Merge Conflicts）。

## 在 C# 代码中构建数据绑定

UI Builder 非常适合使用静态数据（如预定义的 ScriptableObject 资产）进行快速原型设计，但运行时数据往往需要在 C# 中进行动态处理。以下代码示例展示了演示场景中 2 号玩家的血条是如何运作的：

```csharp
using UnityEngine;
using UnityEngine.UIElements;
using Unity.Properties;

public class HealthBar : MonoBehaviour
{
    [SerializeField] PlayerDataSO m_HealthData;

    public void Initialize(VisualElement root)
    {
        // 1. 查询检索昵称文本标签控件
        var playerName = root.Q<Label>("health-bar__player-name");
        
        // 2. 为根元素指派数据源
        root.dataSource = m_HealthData;

        // 3. 调用 SetBinding 建立精准绑定关系
        playerName.SetBinding("text", new DataBinding()
        {
            dataSourcePath = new PropertyPath(nameof(PlayerDataSO.PlayerName)),
            bindingMode = BindingMode.ToTarget
        });
    }
}
```

`HealthBar` 脚本在其 `Initialize` 初始化方法中集中管理这套绑定，通常由主控管理器脚本在 `OnEnable` 生命周期中触发调度：

- 首先，利用 `Q<Label>` 查询定位到昵称文本元素，并将 ScriptableObject 资产赋予数据源。
- 随后，调用 `SetBinding` 核心 API，向目标 `text` 属性注入一份全新的 `DataBinding` 实例，并精确传递 `dataSourcePath` 与 `bindingMode` 参数。

上表中的其余三项绑定均遵循完全相同的模式配置。在演示工程中，拖动 ScriptableObject 资产自带的浮点滑动条，血条界面会展现出极致丝滑的动态实时连动响应。

![](media/image93.jpeg)
_HealthBar 界面与底层 CurrentHealth 数值保持毫秒级同步_

> ## 未决数据绑定工作流
> 
> Unity 6 还支持一种混合数据绑定工作流，将 UI Builder 的可视化排版优势与 C# 脚本的灵活性深度融合。
> 
> 无需在 UXML 中硬编码固定的数据源，你可以仅指定一个 **Data Source Type（数据源类型）**，而将具体的数据源实例暂时保持为“未决（Unresolved）”状态。UI Builder 会用一个空心图标醒目标记这些尚未完全绑定的配置项。这意味着数据路径（Path）和类型（Type）已在编辑器中就绪，但真实的数据源对象留待后续赋值。
> 
> ![](media/image94.jpeg)
> _未决数据绑定在 UI Builder 中以空心图标显示_
> 
> 在游戏运行时，仅需[一行代码](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-runtime-binding-define-data-source.html)即可动态指派数据源。例如：
> 
> ```csharp
> myElement.dataSource = myNewDataSource;
> ```
> 
> 在此处，将 `myNewDataSource` 赋值给 `myElement` 即可瞬间激活并解析 UXML 中预设的占位绑定，驱动 UI 全自动完成刷新。这种模式彻底消除了大量重复繁琐的 `SetBinding` 样板代码，并使 UXML 模板资产保持极致的通用度与复用性。
> 
> 以《Dragon Crashers》官方示例为例：其在 UXML 中预先定义好全部数据路径，而在游戏运行时动态注入真实数据源。
> 
> 当玩家在界面中点击“Next（下一位）”或“Last（上一位）”按钮时，系统直接将当前选中的英雄角色数据赋予为数据源。切换数据源的过程完全无需对 UXML 做出任何修改。
> 
> 一旦新的数据源就位，原本未决的占位绑定便会瞬间呈现出正确的英雄角色属性数值。
> 
> ![](media/image95.jpeg)
> _在《Dragon Crashers》示例项目中动态更新数据源_

> [!NOTE]
> **注意：固定数据源与运行时动态切换的区别**
>
> 若 UXML 文件中硬编码指定了特定的具体数据源（例如 `data-source="PlayerDataSO.asset"`），该绑定关系将被系统固化，无法在运行时动态篡改。若要在运行时动态切换数据源，请务必将 `data-source` 属性留空，或者改用 `data-source-type` 声明数据源类型。
>
> 查阅后文[将列表绑定至 ListView 控件](#实战示例为-listview-列表控件绑定动态数组)可查看此混合数据绑定工作流的另一处工业级实战案例。

## 类型转换器

Unity 6 全新推出的类型转换器（Type Converters）机制，赋予了开发者将底层原始原始数据智能转换为对人类阅读高度友好的前端展示格式的能力。转换器在底层数据模型与 UI 表现层之间扮演着翻译官的角色，使数据在呈现在界面前焕发出直观的直觉美感。

例如，转换器可以将弧度数值动态转换为角度制，或者将纯粹的生命值浮点数值实时映射为血条的颜色渐变。这使得 UI 能够始终以最明晰的方式传递关键游戏信息，同时将复杂的格式转换计算逻辑从表现层彻底解耦剥离。

Unity 6 支持两大类转换器形态：

- **Global Converters（全局转换器）**：注册为全局通用服务，可供全工程任何需要该项类型转换的绑定链路自由复用。例如将所有生命值百分比浮点数统一转换为颜色，或将系统 `Color` 对象无缝转为 USS 所需的 `StyleColor` 样式颜色。
- **Per-Binding Converters（单次绑定转换器）**：仅专属于某项特定数据绑定的局部转换规则，用于满足更颗粒度的特殊业务诉求。

### 实战示例：将生命值数值动态映射为渐变颜色

以随血量高低动态变色的血条为例：通过建立一套带有类型转换器的数据绑定，当生命值处于充沛状态时血条呈现健康绿，血量降低时渐变为警告黄，当生命垂危濒死时则呈现危险红。玩家在激战正酣时无需凝视具体数字，仅凭颜色余光便能精准掌握角色生死安危。

这套实战范例在 QuizU 官方项目的 **DataBindingDemo** 场景中进行了完整落地。

### 配置 HealthDataConverter

在 DataBindingDemo 场景中，`HealthBarWithConverter` 类借由静态工具类 `HealthDataConverter` 统一注册了若干核心 `DataConverters`：

- 将生命值百分比输入映射至颜色渐变曲线，驱动血条背景色彩在鲜绿（满血）至猩红（残血）之间动态流转插值。
- 将浮点数值格式化为规整的百分比字符串（例如 `"75%"`）。
- 将同一百分比数值进一步解构映射为文字战况状态标签（如 `"Full"`、`"Mid"` 或 `"Critical"`）。

以下是 `HealthDataConverter` 核心转换逻辑的源码精粹：

```csharp
public static class HealthDataConverter
{
    static readonly Color s_FullColor = new Color(0.2f, 1f, 0.2f);
    static readonly Color s_MidColor = Color.yellow;
    static readonly Color s_LowColor = new Color(1f, 0.3f, 0f);
    static readonly Color s_CriticalColor = Color.red;

    public static void Register()
    {
        RegisterHealthColorConverter();
        // ...
    }

    static void RegisterHealthColorConverter()
    {
        var colorConverter = new ConverterGroup("HealthColor");
        colorConverter.AddConverter((ref float healthPercentage) =>
        {
            if (healthPercentage > 0.5f)
            {
                return new StyleColor(Color.Lerp(s_MidColor, s_FullColor, (healthPercentage - 0.5f) * 2f));
            }
            else if (healthPercentage > 0.25f)
            {
                return new StyleColor(Color.Lerp(s_LowColor, s_MidColor, (healthPercentage - 0.25f) * 4f));
            }
            else
            {
                return new StyleColor(Color.Lerp(s_CriticalColor, s_LowColor, healthPercentage * 4f));
            }
        });

        ConverterGroups.RegisterConverterGroup(colorConverter);
    }
    // ...
}
```

上述逻辑创建了一个名为 `HealthColor` 的 `ConverterGroup`，它将 0 至 1 范围内的生命百分比浮点数平滑插值运算为介于红色与绿色之间的 `StyleColor` 样式颜色。

`HealthDataConverter` 同时还为文本标签封装了格式化转换器。虽然单个 `ConverterGroup` 允许捆绑多个重载转换器，但在本工程中将其拆分为独立的命名组以获得最优的代码可读性。

![](media/image96.jpeg)
_在 UI Builder 中可视化选用已注册的类型转换器_

### 调用 HealthBarWithConverter

需要特别强调的是：核心转换算法被严谨封装在 `HealthDataConverter` 中，而宿主组件 `HealthBarWithConverter` 仅负责调度启动注册：

```csharp
public class HealthBarWithConverter : HealthBar
{
#if UNITY_EDITOR
    [UnityEditor.InitializeOnLoadMethod]
#else
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
#endif
    public static void RegisterConverters()
    {
        HealthDataConverter.Register();
    }
}
```

值得品味的架构细节包括：

- `UnityEditor.InitializeOnLoadMethod` 确保了转换器组在 Unity 编辑器启动加载瞬间便就绪完毕，使得你在 UI Builder 设计期便能直接看到并可视化应用它。
- `RuntimeInitializeOnLoadMethod` 则确保了当游戏独立打包运行（Runtime）时，转换器能在子系统初始化阶段自动注册生效。
- 借助 `#if UNITY_EDITOR` 预处理宏指令，保证无论处于开发阶段还是真机发布环境，均能精准挂载对应的初始化通道。

### 在 UI Builder 中应用 DataConverters

转换器注册成功后，便可在 UI Builder 中随心所欲地将其赋给任何需要此项转换的数据绑定链：

1. 打开 UXML 文件并选中进度条控件。在 QuizU 项目中，你可以直接打开 **RuntimeDataBinding.uxml** 文件审阅真实配置。
2. 将 Data Source 指派为你的 `PlayerDataSO` ScriptableObject 资产。
3. 将进度条的 `backgroundColor`（背景颜色）样式属性绑定至数据源的 `HealthPercentage` 属性。
4. 在 Converter 下拉选单中，指定选用刚刚注册好的 `HealthColor` 转换器组，驱动百分比自动变色。

![](media/image97.jpeg)
_在 UI Builder 中为血条完整搭建数据绑定与转换器链路_

5. 此时在 Inspector 中拖拽 `PlayerDataSO` 的 `CurrentHealth` 数值滑动条，血条颜色便会呈现出极具视觉冲击力的实时动态变色：在饱满纯绿、预警黄色、警惕橙色直至濒危猩红之间丝滑渐变。

![](media/image98.jpeg)
_HealthColor 转换器随数值跌宕实时掌控进度条的颜色律动_

这套全局注册的 `DataConverter` 目前已成为项目中的通用基础设施，可在任何需要将浮点生命值转换为动态预警色的模块中随时调用。

## 转换器最佳实践

在架构与使用类型转换器时，请牢记以下工程设计守则：

- **严控内存分配（Zero Allocations）**：保持转换委托（Conversion Delegates）极致轻量。由于在数值频繁波动的激战场景中转换器会被极高频反复调用，务必杜绝在转换器内部产生临时托管堆内存分配（如频繁 `new` 对象或发生值类型装箱），全力消除 GC 性能毛刺。
- **职责精简专注**：单个转换器仅聚焦于纯粹、极速的数据映射转换。严禁在转换器内部嵌入繁重的业务计算或长耗时 IO 操作。
- **优先将格式化沉淀于数据源内部**：基础而固定的展现转换（例如提前在 ScriptableObject 属性中以 `string` 形式格式化好百分比文本），可以直接在数据源的 C# 属性中处理完毕；仅将专属于 UI 动态展现（如驱动样式表 `StyleColor`）的转换职责赋予 DataConverters。

## 实战示例：为 ListView 列表控件绑定动态数组

根据游戏品类的不同，界面中普遍需要展示各色各样的集合类动态数据——诸如掉落战利品背包栏、追踪日常任务进度的任务手账、亦或呈现全球玩家竞技段位的排行榜榜单等。

[ListView](https://docs.unity3d.com/Packages/com.unity.ui%401.0/api/UnityEngine.UIElements.ListView.html) 提供了高度封装、性能卓越的滚动视图列表接口，是呈现海量集合数据的工业级首选。Unity 6 借助全新运行时数据绑定对 ListView 进行了深度赋能，彻底淘汰了以往必须手写繁琐脚本去监听增删改并强行刷新 UI 视图的历史包袱。

在早期 Unity 版本中，配置 ListView 必须编写复杂的样板代码来负责单行池化生成以及刷新回调绑定。而在 Unity 6 中，ListView 支持直接与数据源建立原生绑定，当底层数据列表发生元素增删或重新排序时，界面视图将自动追踪变动并自适应无缝刷新。

官方 Demo 场景中提供了一个将 ListView 与一组 `PlayerDataSO` ScriptableObject 数组进行数据绑定的范例。这能轻松支撑起类似多人联机大厅准备名单或积分龙虎榜等核心界面。

![](media/image99.jpeg)
_TeamList 控件演示将数据列表与 ListView 控件建立原生绑定_

通过运行时数据绑定，你可以将 ListView 控件直接挂接至 `TeamSO` 等数据源资产上。系统在后台全权代劳了视图更新的脏标记追踪。

将 ListView 绑定至列表的核心架构模式，涉及先在 UXML 中配置“未决绑定占位符（Unresolved Bindings）”，随后在游戏运行时由轻量 C# 脚本最终组装激活。

### 搭建列表与单项模板

依序执行以下规范步骤，即可完成 ListView 数据绑定的全部铺设：

1. **确立核心数据源**：ListView 依赖一个集合型数据载体。在 Demo 中，一个名为 `TeamSO` 的 ScriptableObject 持有着 `List<PlayerDataSO>` 列表，列表中的每个数据项精准对应 ListView 中的一行数据单元。
2. **设计 UXML 单项模板（Item Template）**：在 UI Builder 中设计一份独立的 UXML 模板（VisualTreeAsset），定义单行单元格的视觉结构。例如 Demo 中的 `team-list-item` 模板包含一个呈现玩家昵称的文本标签与若干头像贴图框。此时，先不要直接在模板内写死静态数据源资产，而是在 UI Builder 的 Data Source 选项中选择配置 **Data Source Type** 与 **Data Source Path**。这会刻意将绑定保持在“未决（Unresolved）”状态，留待运行时动态注入。

![](media/image100.jpeg)
_在 UI Builder 中设计独立的单元格视觉树模板资产_

3. **在主界面装配 ListView 控件**：在承载整体页面的主 UXML 文件中拖入一个 ListView 控件。随后在 Inspector 中将刚刚制作好的单项模板资产拖入其 **Item Template** 属性插槽中。此时，ListView 已经获知了每行单元格应有的骨架排版，但尚且虚位以待，不知道具体该展示哪支队伍的数据。

![](media/image101.png)
_将模板资产注入 ListView 控件的 Item Template 属性中_

官方示例中的 ListView 仅开启了若干基础配置。关于更深层次的高级虚拟化列表调优，可查阅官方 [ListView 专有 API 手册](https://docs.unity3d.com/Packages/com.unity.ui%401.0/api/UnityEngine.UIElements.ListView.html)。

### 在运行时完成最终绑定装配

游戏启动后，一段极其简短的 `TeamList` 控制脚本即可瞬间完成最终的数据源装配，彻底激活先前悬而未决的绑定链路：

```csharp
// 1. 指定实际的数据源实例
m_ListView.dataSource = m_TeamData;

// 2. 将 ListView 的 itemsSource 属性无缝绑定至 TeamSO 的 Players 集合字段
m_ListView.SetBinding("itemsSource", new DataBinding
{
    dataSourcePath = new PropertyPath("Players")
});
```

在上述代码中，包含真实战队名单的 `m_TeamData`（`TeamSO` 实例）被注入给 ListView 的 `dataSource`。仅仅调用一次 `SetBinding`，便将数据源内部的 `Players` 列表与列表控件核心的 `itemsSource` 完成了深度绑定，UI 随即自动为每个队员实例化对应的行视图。

正因为单元格内部的属性绑定早已在 UXML 模板中以“未决绑定”的形式布局妥当，开发者完全无需用循环遍历去逐一寻找每个单元格进行手工赋值。UI Toolkit 运行时内核会在底层自动解析这套链路，以极致优化的性能并发填充全量单元数据。

此后，只要底层数据源的 `Players` 列表发生任何风吹草动（无论是招募新队员、移除队员、抑或对队员名次执行重新排序），所有变动均会在毫秒级内自动同步呈现在 UI 屏幕上，全程无需编写任何额外的手工刷新代码。

![](media/image102.png)
_UI 界面瞬间、自适应地如实反映底层 Players 玩家列表的数据波动_

这种“UXML 预置路径占位符 + 运行时注入数据源”的混合式绑定架构，能够从根本上歼灭大量毫无技术含量的机械性样板胶水代码。

倘若后续重构了底层数据实体模型，整套 UI 的绑定链路也无需伤筋动骨推倒重来。只需在工程启动装配点处做单点适配，整套庞大的 UI 便能自动连接至崭新的数据中枢。

关于 ListView 列表绑定的全景技术细节，可深度参考[官方专题指南](https://docs.unity3d.com/Packages/com.unity.ui%401.0/api/UnityEngine.UIElements.ListView.html)。

## 数据绑定性能优化指南

高效而克制的数据绑定架构是确保大型项目 UI 丝滑流畅、告别卡顿的定海神针。杂乱无章、缺乏节制的冗余绑定会导致系统在后台产生海量无效计算，白白吞噬宝贵的 CPU 运算周期，这一隐患在复杂度高、界面元素密集的核心界面中尤为致命。

在默认策略下，运行时数据绑定系统会在每帧（Every Frame）对 UI 元素进行持续轮询同步。对于轻量小型工程，这种积极的更新策略带来了令人满意的即时响应性；然而对于包含成百上千个活跃绑定的工业级大型项目，这必将沦为不可忽视的性能瓶颈。

本节系统总结了在大中型商业项目中大幅优化数据绑定执行效率的核心技法。

### 警惕值类型装箱隐患

若你的数据源中广泛使用了值类型（Value Types，例如 `int`、`float`、以及各类自定义 `struct` 结构体），必须对装箱开销（Boxing Costs）保持高度警惕。由于底层的 `dataSource` 属性在内部以泛型对象（`object`）形态流转运作，高频触发的值类型至引用类型的隐式转换会产生源源不断的堆内存分配碎片。

为了根治这一潜在隐患，对于包含值类型属性的绑定链路，务必精简非必要的过度刷新，严控无效的数据轮询。

### 消除系统级性能开销

首先，全面排查工程中是否存在对同一个元素重复绑定多次的冗余配置，或是否存在对长年恒定不变的死数据建立的“僵尸绑定”。果断合并或剔除这些无效负载，减轻系统开销。在设计数据结构时，尽量采用扁平直接的简单结构，杜绝深层嵌套的复杂多级对象层级树，防止频繁而深度的层级寻址引发性能恶化。

对于涉及复杂几何或耗费算力的衍生数值，务必建立预计算与数据缓存机制。直接将 UI 绑定至这些预先计算好的轻量缓存字段上，避免绑定系统在每帧轮询时反复执行高开销的数学运算。

确保绑定的每一个元素都真正存在高频动态更新的现实诉求。对于那些生命周期内极少变动的低频元素，果断移除自动数据绑定，改用事件触发驱动的单次手动赋值更新。

### 善用更新触发器

绑定系统的刷新节奏直接受控于[更新触发器（Update Triggers）](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-runtime-binding-mode-update.html)。更新触发器精细决定了 UI 究竟以何种频率与底层数据源进行数据同步，是平衡系统性能表现与交互响应速度的核心杠杆。可选的触发策略如下：

- **Every Frame（每帧轮询）**：每帧持续执行无条件刷新。仅适用于需要极高帧率连续变动的关键动画或高灵敏度控件（例如战斗中的生命值血条）。
- **On Change Detection（变动检测时触发）**：仅在系统监测到数据源确实发生实质性数据改变时触发刷新；若当前环境不具备脏检测能力，则自动降级为每帧轮询。非常适合角色属性面板、以及依赖可观察数据模型（Observable Data）的背包列表等场景。
- **When Marked as Dirty（标记为脏时触发）**：对于更新频率极低的大量冷门界面，彻底关闭自动轮询，仅在业务代码显式调用 `MarkDirty()` 方法时才触发单次局部刷新周期。这是系统设置菜单、成就面板等绝大多数低频 UI 的绝佳优化选择。

通过因地制宜地为各类 UI 控件量身定制契合其业务特征的更新触发器，开发者可以在极致响应与卓越性能之间达成完美的黄金平衡。

### 版本化与精细化变动追踪

为了彻底根除无意义的空转轮询，你可以将版本控制与局部脏标记机制深度内嵌至数据源实体中。

UI Toolkit 提供了两大专业接口，助力构建高能效的数据绑定体系：

- [IDataSourceViewHashProvider](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.IDataSourceViewHashProvider.html)：利用版本哈希值（Version Hash）宏观监控数据源的整体健康状态，仅当数据源产生实质性全局哈希碰撞偏移时才激活 UI 刷新。在数据相对静态或半静态的低频波动场景下表现优异。
- [INotifyBindablePropertyChanged](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.INotifyBindablePropertyChanged.html)：将脏标记追踪精确下沉至具体的单项属性成员维度，确保唯有真正发生数值突变的特定字段所牵扯的 UI 控件才会发生局部重绘。这提供了极其精密、细致入微的颗粒度控制力。

在数据源类中接入实现上述接口，既可单独使用亦可双剑合璧，为大型项目构建起坚不可摧的高性能数据通信网络。欲了解更深层的高级用法与最佳实践，可深入阅读[官方数据源定义规范文档](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-runtime-binding-define-data-source.html)。

> [!TIP]
> **提示：获取更多 UI Toolkit 性能优化技巧**
>
> 在 [Unite 2024 关于 UI Toolkit 性能优化的专题演讲](https://www.youtube.com/watch?v=bECmaYIvZJg&t=2131s) 中，你将深入学习链式 Draw Call（Chained Draw-calls）的底层实现细节及其对缓冲区大小（Buffer Sizes）的深远影响、动态图集（Dynamic Atlasing）工程最佳实践，以及如何应对自定义 Shader 和 3D UI 等当前限制的规避技巧。

# 本地化

为 UI 界面进行本地化多语言适配，能帮助你的游戏跨越国界与全球玩家建立情感共鸣，让应用程序无论在何种语言环境下都能传递出自然亲切的本土化体验。

Unity 6 通过将 [Localization](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Locale.html) 官方功能包与 UI Toolkit 进行原生深度整合，极大简化了这一重度研发流程。这种端到端的无缝集成赋予了开发者向世界各地玩家分发定制化区域内容的能力。

Unity 本地化系统的基石是 [Locale](https://docs.unity3d.com/Packages/com.unity.localization%401.5/api/UnityEngine.Localization.Locale.html) 类。它代表某种特定的语言与文化区域，统筹管控着货币符号、数字计量排版等一系列地域性排版规范。

接下来，我们将通过简洁生动的案例，演示如何在 UI Toolkit 中搭建本地化系统。借由这套工程配置，你的应用程序将能够根据玩家选定的 Locale 动态智能响应并实时切换全部界面内容。

![](media/image104.png)
_在《UI Toolkit Sample —— Dragon Crashers》中展示的西班牙语本地化实战效果_

## 本地化运作机制

Unity 本地化功能包包含以下核心特性：

- **文本本地化（String Localization）**：通过 [`LocalizedString`](https://docs.unity3d.com/Packages/com.unity.localization%401.5/api/UnityEngine.Localization.LocalizedString.html) 类统一管理文本资产，当游戏在运行时切换 Locale 时，UI 文字会自动实时刷新。结合[智能字符串（Smart Strings）](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Smart/SmartStrings.html)技术，你可以轻松注入动态参数占位符、处理复数单复数语法，并自适应各语种复杂的特殊语法规则。
- **资产本地化（Asset Localization）**：根据当前 Locale 动态替换纹理贴图、音频乃至模型 Prefab，使本地化支持不仅局限于纯文本，更能延伸至图腾与文化视觉资产。
- **数据绑定深度联动（Data Binding）**：Localization 功能包与 UI Toolkit 的运行时数据绑定引擎深度交融，将 UI 控件与[字符串表及资产表（String and Asset Tables）](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/LocalizationTablesWindow.html)建立原生通信。底层数据、语言环境或异步加载状态的变动都会自动触发 UI 视图更新。
- **集中式资产表管控（Table Management）**：字符串表与资产表以键值对（Key-Value Pairs）形式结构化存储多语言翻译文本与多媒体资产。编辑器提供了专属可视化工作区，集中宏观审阅全工程的所有本地化资产。
- **无缝即时切语言（Locale Switching）**：在游戏运行期间无需重启进程即可实现毫秒级语言热切换。当玩家在设置中挑选新语言时，整套 UI 会瞬间平滑响应变动。

> [!TIP]
> 当适配不同语种时（例如德语等单词长度通常显著偏长的语言），务必充分利用 UI Toolkit 自带的 Flexbox 弹性容器与自适应尺寸（Auto-sizing）特性。这能确保控件根据文本动态拉伸，避免在不同语种切换时发生尴尬的文字越界与排版溢出破损。

## 本地化基础配置

若要在 UI Toolkit 中开启本地化支持，请遵循以下核心步骤搭建多语言内容并将其与 UI Builder 控件完成数据绑定：

![](media/image105.jpeg)
_在 Package Manager 中安装 Localization 官方功能包_

**1. 初始化本地化配置（Localization Settings）**：在 Package Manager 中安装 Localization 功能包后，进入 **Project Settings > Localization**（项目设置 > 本地化）窗口，点击创建并配置全局 `Localization Settings` 资产。该资产将统筹调度全工程的全部多语言资源。

![](media/image106.jpeg)
_在 Project Settings 窗口中创建并配置 Localization Settings 全局资产_

**2. 创建支持的区域语言（Locales）**：打开 Locale Generator（区域生成器），声明工程规划支持的目标语种与地理区域。系统会为每个选定的语言生成专属的 Locale 资产，以符合国际标准的二位语言代号命名（例如英语为 `"en"`、法语为 `"fr"`、西班牙语为 `"es"`、简体中文为 `"zh-Hans"` 等）。在此处指定游戏启动时的默认主语言。

![](media/image107.jpeg)
_添加并生成支持的 Locale 语言资产_

**3. 创建字符串表与资产表（String and Asset Tables）**：利用字符串表（String Tables）存储各语种的翻译文本。在此登记文本类 UI 控件（如文本标签、按钮字面、下拉选项等）的多语言翻译字典。

![](media/image108.jpeg)
_创建字符串表与多媒体资产表_

4. 打开本地化表格窗口（**Window > Asset Management > Localization Tables**），为界面中的每个文本元素添加键值对。每个 Key（键）代表唯一的文本语义代号（如标签或按钮名），而 Value（值）则是该代号在各个 Locale 下对应的多语种译文。
5. 将特定地域专用的美术资源（如标志图或 GameObject）存入资产表（Asset Tables）中。例如，为各个语言环境配置专属的国旗图标或特定文字图案贴图。通过相同的 Key 关联各个区域的专属资产，以贴合当地文化审美习惯。

![](media/image109.jpeg)
_结构化的键值对代表着每个需要被本地化的 UI 元素_

**6. 在 UI Builder 中设计 UXML 布局**：在 UI Builder 中设计包含 Button、DropdownField、Label 等标准控件的 UXML 页面。在演示场景中，该 UXML 展示了若干待本地化的控件范例。对于文本字段，关联引用字符串表中的条目；对于非文本属性（如背景贴图），关联引用资产表中的条目。

> [!NOTE]
> **演示工程场景：QuizU 中的本地化示例**
>
> 你可以在 QuizU 示例项目中附带的 **LocalizationDemo** 场景中找到完整的本地化实现范例。
>
> 若要在运行时进入该场景，可在启动后导航至主菜单并选择 **Demos > Localization**；或者在禁用引导加载器（**Quiz > Don't Load Bootstrap Scene on Play**）后，直接打开并加载 **LocalizationDemo** 场景。

![](media/image110.jpeg)
_在 UI Builder 中直接为本地化字符串与资产配置数据绑定_

**7. 在 UI Builder 中建立数据绑定**：这正是 UI Toolkit 运行时数据绑定大显身手的时刻。在 UI Builder 树中选中目标控件，展开 Inspector，在内容字段（如 Label 的 `text` 或容器的 `backgroundImage`）右侧三点菜单中选择 **Add Binding**。将绑定类型选定为 **LocalizedString** 或对应的本地化资产类型，并将其索引至字符串表或资产表中的具体条目。

![](media/image111.jpeg)
_借助 Game 视图顶部的 Locale 下拉选单实时预览多语言切换表现_

8. **测试验证**：利用 Game 视图控制栏上新出现的 **Locale** 下拉列表，可以在编辑器运行期任意自由切换语言，实地检验各个 UI 元素在不同语种排版下的视觉呈现。

至此，基础架构搭建完毕！在当前示例中，按钮与文本标签已能根据所选语言实现毫秒级自动切换。若要覆盖全游戏界面，只需将所有界面的文本项逐一登记至字符串表中即可。

Localization 功能包在内容组织维度具备极高的架构灵活性。建议使用多张独立的字符串表将大型项目按业务模块拆解为清晰的子集（如 UI 文案表、剧情对话表、道具装备表等），并结合资产表统筹打理纹理与其他非文本资产。

在 UI Builder 中添加本地化绑定后，底层的 UXML 文件会直接记录这些本地化元数据，生成类似如下的代码块，将属性与具体表条目精准挂钩：

```xml
<Bindings>
    <UnityEngine.Localization.LocalizedString property="text" table="GUID:6aaa262cde38a4024bc3fc7f5ce6d50d" entry="Id(104135776002048)" />
</Bindings>
```

上述 UXML 片段在底层建立了将 UI 控件的 `text` 属性映射至字符串表条目的数据绑定通路。每当本地化数据表内容发生更新时，已绑定的 UI 控件便会自动刷新呈现最新文案。

> [!NOTE]
> 虽然 UI Builder 极大地降低了数据绑定的门槛，但经验丰富的资深开发者同样可以在 IDE 中直接手动手写与重构 UXML 代码，以实现对复杂界面的极限批处理与版本控制把控。

## 使用 Localization API 开展编程式控制

虽然 Game 视图顶部的 Locale 下拉列表在编辑器期极度方便调试，但该辅助工具在最终独立导出的发布版游戏中并不存在。为了让玩家在游戏实机设置菜单中自由挑选语言，我们需要编写自定义 UI 来调度语言切换。

### 切换当前 Locale

只要掌握了目标语种的二位语言代号（Locale Code），便可直接通过 `LocalizationSettings` 核心 API 激活对应的语言。随后将该操作接入按钮的 `clicked` 交互操作器，或使用 `RegisterCallback<ClickEvent>` 监听器进行驱动。

示例工程中的 `LocalizationDemo` 脚本展示了标准实现：

```csharp
void SelectLocale(string localeCode)
{
    Locale locale = LocalizationSettings.AvailableLocales.GetLocale(localeCode);
    LocalizationSettings.SelectedLocale = locale;
}

void RegisterCallbacks()
{
    m_ButtonDanish.clicked += () => SelectLocale("da");
    m_ButtonEnglish.clicked += () => SelectLocale("en");
    m_ButtonSpanish.clicked += () => SelectLocale("es");
    m_ButtonFrench.clicked += () => SelectLocale("fr");
}
```

每个语言按钮在被点击时均会触发对应的语言切换。当玩家点击英语、法语、西班牙语或丹麦语按钮时，整套 UI 的文字将在瞬间无缝热更。

![](media/image112.png)
_通过玩家交互按钮在运行时实时切换不同语言_

### 在代码中调用 `SetBinding`

在 UI Builder 中可视化配置绑定固然轻松直观，但在某些动态生成的场景下，我们必须在 C# 代码中动态建立绑定（例如程序化动态生成的弹出式控件，或在游戏玩法进行中动态拉取的文案）。

若要在 C# 中手动搭建数据绑定，可直接在视觉元素上调用 `SetBinding` 方法。以下代码演示了如何将 `Label` 的 `text` 属性动态绑定至 `LocalizedString` 条目：

```csharp
using UnityEngine;
using UnityEngine.Localization;
using UnityEngine.UIElements;

public class LocalizationDemo : MonoBehaviour
{
    // 在Inspector中赋值
    [SerializeField] LocalizedString m_LocalizedText;

    Label m_LocalizedLabel;
    UIDocument m_UIDocument;

    void Start()
    {
        m_LocalizedLabel = m_UIDocument.rootVisualElement.Q<Label>("text label");
        m_LocalizedLabel.SetBinding("text", m_LocalizedText);
    }
}
```

在此实现中，`m_LocalizedText` 在 Inspector 中预先关联了特定数据表条目。代码将 `m_LocalizedLabel` 的 `text` 属性与其挂钩，使其在 Locale 切换时自动响应刷新。

### 监听语言切换生命周期事件

在某些高级场景下，除了单纯更新文案，语言切换往往需要伴随额外的系统级响应。通过监听 `LocalizationSettings` 的 [`SelectedLocaleChanged`](https://docs.unity3d.com/Packages/com.unity.localization%401.5/api/UnityEngine.Localization.Settings.LocalizationSettings.SelectedLocaleChanged.html?q=SelectedLocaleChanged) 事件，即可在语言变更的瞬间执行定制化的业务回调：

```csharp
using UnityEngine;
using UnityEngine.Localization;
using UnityEngine.Localization.Settings;

public class LocalizationExample : MonoBehaviour
{
    void OnEnable()
    {
        LocalizationSettings.SelectedLocaleChanged += OnLocaleChanged;
    }

    void OnDisable()
    {
        LocalizationSettings.SelectedLocaleChanged -= OnLocaleChanged;
    }

    void OnLocaleChanged(Locale newLocale)
    {
        // 当区域语言发生变动时执行相应逻辑，例如微调特殊排版或调整字体行距
        Debug.Log($"Locale changed to: {newLocale.Identifier.Code}");
    }
}
```

在此范例中，每当 Locale 变迁时均会触发 `OnLocaleChanged` 回调。你可以借此契机动态重排 UI 布局，尤其是当某些语种翻译过长、需要动态调整外边距或缩放比例以避免排版割裂时。

## 深入字符串表

本地化开发的核心工作量往往集中在[字符串表（String Tables）](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/StringTables.html)的维护上。

打开 Localization Tables 窗口（**Window > Asset Management > Localization Tables**），新建或选中一个字符串表集合（String Table Collection），即可在此集中录入新键名、规整唯一标识符并录入各语种的对照翻译。

### 导入与导出字符串资产

#### CSV 表格支持

你可以直接通过导入外部 CSV（逗号分隔值表格）文件来快速批量填充字符串表，这使得策划与外部专业本地化翻译团队能够在 Unity 外部（如 Excel 中）高效协作。同时，你也可以将现有的字符串表整体导出为 CSV 文本文件以供外发校对。

![](media/image113.jpeg)
_支持一键无缝导入与导出 CSV 本地化数据文件_

在外部更新 CSV 文件后，重新将其导入回 Unity，系统将基于 Key 主键全自动比对并批量更新条目。

#### Google Sheets 云端协同表格同步

为了将项目直接与 Google Sheets 线上协作表格相连，需要引入 [Sheets Service Provider](https://docs.unity3d.com/Packages/com.unity.localization%401.5/api/UnityEditor.Localization.Plugins.Google.GoogleSheetsExtension.SheetsServiceProvider.html) 资产。该资产负责处理网络身份验证，并支持直接在 Unity 编辑器内拉取或推送线上云表格。

通过右键菜单 **Assets > Create > Localization > Google Sheets Service** 即可创建该资产。

![](media/image114.png)
_创建 Google Sheets Service 并进行云端授权_

Google Sheets Service 提供两种授权方式：**OAuth** 或 **API Key**。若需要对私有在线文档进行读写双向同步，请选择 OAuth；若仅需从公开只读文档拉取数据，使用 API Key 即可。欲获取完整读写权限，需按照[谷歌官方文档：Authorizing Requests](https://developers.google.com/sheets/api/guides/authorizing) 申请授权。

若要将字符串表集合与 Google Sheet 在线文档建立锚定，需在集合资产的 **Extensions**（扩展插件）列表中添加 **Google Sheet Extension**。在 Inspector 中选中字符串表资产，点击 Extensions 右侧的 **(+)** 按钮添加即可。单个字符串表集合支持挂载多个扩展，允许为不同语言指派各自独立的线上子表。

随后将该扩展连接至刚刚配置好的 Sheets Service Provider 资产上。详细配置参见[官方指南](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Google-Sheets-Sheets-Service-Provider.html)。

![](media/image115.jpeg)
_将 Google Sheets 服务挂接至 StringTable 资产的 Extensions 列表中_

链路打通后，非程序专业的美术、文案与本地化外包团队便能直接在浏览器中协同修改翻译文案，Unity 客户端一键点击即可完成云端同步更新。

### 使用智能字符串

在处理包含动态参数的动态拼接文本时，[智能字符串（Smart Strings）](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Smart/SmartStrings.html) 是相比传统 `string.Format` 更加强大得多的高级方案。它引入了由数据驱动的模板引擎，开箱即用支持条件判断分支、单复数智能裁决、动态列表串联等复杂的语种专属语法特性，大幅化解多语言环境下的语法冲突。

若要在某个条目上启用智能字符串，在 Localization Tables 窗口中选中该行，在其选项菜单 (⁝) 中勾选 **Smart Format**，确认条目旁边亮起 **{S}** 标识即可。

也可以直接在 Inspector 中的 **Localized String Editor** 勾选 **Smart** 复选框。

![](media/image116.jpeg)
_在字符串表窗口或 Inspector 中随时开启 Smart Strings 特性_

### 在 C# 脚本中驱动 Smart String

在业务脚本中操控智能字符串：

- **配置带有参数占位符的条目**：智能字符串由静态文字与包含在 `{}` 花括号内的动态占位符共同构成，类似于 `string.Format` 但拥有指数级提升的排版表现力。在字符串表中录入如 `"Welcome, {0}!"` 的条目，其中 `{0}` 作为运行时动态注入数据的插槽。
- **结合 LocalizedString 与 Arguments 参数**：在脚本中获取该 `LocalizedString`，并通过 `Arguments` 属性传递动态实参。例如：

```csharp
// 将占位符替换为玩家昵称（例如将 "Welcome, {0}!" 格式化为 "Welcome, Player One!"）
m_PlaceholderLabel = root.Q<Label>("welcome label");
m_PlaceholderMessage.Arguments = new object[] { m_PlayerName };
m_PlaceholderLabel.SetBinding("text", m_PlaceholderMessage);
```

上述代码将 `LocalizedString` 绑定至文本控件的 `text` 属性，并在运行时动态注入真实玩家昵称。原始条目 `"Welcome, {0}!"` 在屏幕上将呈现为生动的 `"Welcome, Player One!"`。

### 深入解析占位符高级语法

智能字符串中的占位符绝不仅限于简单的 `{0}` 数字替换。它们被精心设计以应对极度严苛的复杂自然语言场景。事实上，一个高级占位符由以下精密部件协同构成：

- **Selector（选择器）**：确定从哪个数据字段提取输入（例如 `{player.name}` 直接索引玩家对象的 name 属性）。
- **Formatter Name（格式化器名称）**：指定具体采用哪个语法格式化器（如 `plural` 用于单复数运算）。
- **Formatter Options（格式化器配置项）**：定制格式化器的细微行为（例如定义单数形式与复数形式的词尾）。
- **Format（格式串）**：决定最终呈现在屏幕上的排版样式。

![](media/image117.jpeg)
_一个高级智能占位符由多重结构化语法构成_

[选择器（Selectors）](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Smart/SmartStrings.html#selector) 极具灵活性，支持在运行时动态反射查询对象的属性或字段。例如，使用 `{gameObject.name}` 可直接获取 GameObject 的名称，而 `{slider.value}` 可实时提取滑动条控件当前的浮点数值。

[格式化器（Formatters）](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Smart/SmartStrings.html#formatters) 负责将提取到的原始数据重塑为合乎人类自然语法的最终文本。支持时间日期格式化、列表枚举、复数形态裁决甚至布尔分支判断。

官方示例工程中演示了两种高频**格式化器**：

- 条件分支格式化器
`{0:choose(1|2|3):morning|afternoon|evening|anytime}` 会根据传入数值（1、2 或 3）智能从候选词库中挑出 `"morning"`、`"afternoon"` 或 `"evening"`。

- 复数格式化器
`{0:plural:one item|{} items}` 针对英文等语种，当数值为 1 时自动输出单数 `"one item"`，大于 1 时自适应输出带数字的复数 `"5 items"`。在 Inspector 中调节数值并进入 Play 模式，即可领略自适应语言魔法。

![](media/image118.jpeg)
_Smart Strings 是传统 string.Format 在多语言工业场景下的终极进化形态_

智能字符串内置了多套功能完备的开箱即用格式化器：

- [**Choose Formatter**](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Smart/Choose-Formatter.html)：根据数值输入执行条件分支映射。
- [**Plural Formatter**](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Smart/Plural-Formatter.html)：根据数量自适应应用各语种的单复数规则。
- [**Time Formatter**](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Smart/Time-Formatter.html)：按照地域习惯专业排版日期与时间。
- [**Conditional Formatter**](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Smart/Conditional-Formatter.html)：实现类似 if/else 的布尔逻辑分支文本判断。
- [**List Formatter**](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Smart/List-Formatter.html)：优雅串联数组或列表集合（例如自然添加逗号与 `"and"`）。
- [**Is Match Formatter**](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Smart/IsMatch-Formatter.html)：基于正则表达式匹配执行文本动态映射。

你还可以使用扩展 API 打造专属于本项目的[自定义格式化器（Custom Formatter）](https://docs.unity3d.com/Packages/com.unity.localization%401.5/manual/Smart/Creating-a-Custom-Formatter.html)。

## 字符串预处理

在某些深度定制的业务场景下，直接将 UI 控件裸绑定至 `LocalizedString` 可能难以完全满足诉求。例如，部分控件需要在文字吐出前叠加严密的业务过滤或复合字符串拼接。此时，我们可以在文案呈现在 UI 之前对其进行程序化预处理。

### 使用 `GetLocalizedString`

[GetLocalizedString](https://docs.unity3d.com/Packages/com.unity.localization%401.5/api/UnityEngine.Localization.LocalizedString.GetLocalizedString.html) 核心方法在此派上用场：它能在运行时将 `LocalizedString` 瞬间解析转换为普通的 C# 标准 `string`。这赋予了我们在向 UI 暴露最终文案之前，先期执行格式追加、前后缀拼接或字符清洗的绝对自由度：

```csharp
[SerializeField] int m_PlayerLevel = 1;

LocalizedString m_LevelMessage = new LocalizedString("My_Table", "My_Entry");

// 该属性解析获取本地化字符串，并将占位符 {0} 替换为玩家等级数值
[CreateProperty] 
public string LevelMessage => m_LevelMessage.GetLocalizedString(m_PlayerLevel);
```

在此示例中，`LevelMessage` 属性将占位符替换为玩家等级数值。通过附加 `[CreateProperty]` 特性，该属性可直接接入 UI Toolkit 的运行时数据绑定管线，无缝与任何前端 Label 相连。

对于简单的字符串拼接，使用类似上述的封装属性即可彻底消灭繁琐的事件监听代码。

### 监听 `StringChanged` 事件

`LocalizedString` 自带的 [StringChanged](https://docs.unity3d.com/Packages/com.unity.localization%401.5/api/UnityEngine.Localization.LocalizedString.StringChanged.html) 事件是进行深度预处理的绝佳枢纽。每当该本地化字符串发生实质性更迭（例如 Locale 切换触发重新加载）时，该事件均会精准激活回调，允许你在重绘前介入拦截：

```csharp
LocalizedString localizedString = new LocalizedString("My_Table", "My_Entry");
localizedString.StringChanged += OnLocalizedStringChanged;

void OnLocalizedStringChanged(string value)
{
    // 示例：根据前置业务状态动态追加标签前缀
    string processedString = $"[Prefix] {value}";

    // 将预处理后的字符串更新至 UI 控件中
    m_TextLabel.text = processedString;
}
```

### 驱动复杂的动态 UI 复合控件

字符串预处理技术绝不仅限于基础的单行文本。在处理复杂的复合型数据结构时（例如下拉选单 DropdownField），单纯依靠 Smart String 很难独自完成动态列表构建，此时预处理机制展现出强大的统治力。

例如，`DropdownField` 的 `choices` 属性本质上是一个纯字符串数组列表（`List<string>`）。借助预处理，我们可以在玩家切换语种时，动态解构并重新重构整套选项文字，确保下拉列表中的每一行都完美贴合选定的 Locale。

在示例场景的 `PreprocessDemo` 脚本中，正是通过响应 `StringChanged` 事件，动态清空并实时重建了下拉选单的所有选项：

![](media/image119.png)
_借助 StringChanged 事件对本地化字符串执行预处理，动态重构复杂控件数据源_

下面是 `PreprocessDemo` 脚本里的一段摘录，用来说明这是怎么做的：

```csharp
[SerializeField] LocalizedString m_Choice1LocalizedString;
[SerializeField] LocalizedString m_Choice2LocalizedString;
[SerializeField] LocalizedString m_Choice3LocalizedString;
[SerializeField] LocalizedString m_Choice4LocalizedString;

public void Initialize(VisualElement root)
{
    m_DropdownField = root.Q<DropdownField>("dropdown field");

    m_Choice1LocalizedString.StringChanged += UpdateDropdownChoices;
    m_Choice2LocalizedString.StringChanged += UpdateDropdownChoices;
    // ... 注册其他选项监听

    // 初始填充选项
    UpdateDropdownChoices(null);
}
```

当 `StringChanged` 事件触发时，下拉框的选项会重新构建，并且保留当前选中项：

```csharp
void UpdateDropdownChoices(string value)
{
    if (m_DropdownField == null) return;

    // 暂存当前选中的索引位置
    int selection = m_DropdownField.index;

    // 清空先前的选项列表
    m_DropdownField.choices.Clear();

    // 重新添加当前最新的本地化字符串
    m_DropdownField.choices.Add(m_Choice1LocalizedString.GetLocalizedString());
    m_DropdownField.choices.Add(m_Choice2LocalizedString.GetLocalizedString());
    // ... 添加其余各选项

    // 恢复先前选中的索引与数值
    m_DropdownField.index = selection;
    m_DropdownField.SetValueWithoutNotify(m_DropdownField.choices[selection]);
}
```

> [!NOTE]
> 在重塑下拉选单时，调用 `SetValueWithoutNotify` 能在无感刷新显示文本的同时，坚决抑制 `ChangeEvent` 事件的误触发。这能彻底杜绝由于选项变更引发的死循环递归更新，并在语言切换后完美守护玩家先前的选项位置。
> 
> 在示例项目中，`DropdownField` 会根据 `LocalizedString` 的值动态更新其选项。每次选中新的 Locale，更新后的语言就会传到下拉选项里。
> 
> 预处理还可以作为额外手段，帮你做出本地化、且能感知上下文的 UI。智能字符串已经能处理占位符、复数等许多本地化任务，但再加一层预处理，能提供智能字符串单独做不到的额外灵活性和格式化能力。

## 多媒体资产本地化

尽管文本在本地化中占据半壁江山，但优秀的美术体验往往还需要针对特定地域特化非文本的多媒体资产。例如，工程中需要根据语言不同，动态切换显示各国的国旗徽标或经过本地化重新绘制的招牌贴图。

![](media/image120.jpeg)
_国旗与不同语种的“Hello, world”艺术字贴图分别代表各个特定的 Locale_

### 搭建资产本地化体系

资产本地化的整体工作哲学与字符串本地化一脉相承。如同使用字符串表管理文案一样，开发者利用资产表（Asset Tables）统筹管理多媒体资源。两类表格在工作流、Key 条目映射以及在 UXML/代码中的引用模式上保持着高度的一致性。

本地化资产既可以在 UI Builder 中进行可视化数据绑定，亦可在 C# 脚本中纯代码驱动。例如，你可以直接将某个视觉元素的 `style.backgroundImage`（背景贴图）属性无缝绑定至一张多语言 Sprite 或 Texture。

在官方示例工程中：

- 其中一个图形元素的数据绑定完全是在 UI Builder 中通过 UXML 可视化配置的；
- 另一个图形元素的绑定则由纯 C# 脚本在运行时动态装配。

在游戏运行时随心切换语言，你会发现国旗图标与多语言文本标签在毫秒级内齐刷刷同步变阵，带来浑然一体的沉浸感。

![](media/image121.png)
_本地化纹理（LocalizedTextures）随 Locale 实时联动无缝换肤_

### 资产表与字符串表的异同对比

两者的底层架构同气连枝，均支持按语言维度检索资产并在运行时动态拉取。但有两点核心技术差异值得关注：

- **事件通知机制**：资产表使用专属的 `AssetChanged` 事件来广播多媒体资源的更迭通知，替代了字符串专属的 `StringChanged` 事件。
- **绑定属性映射**：虽然两者均使用统一的 `SetBinding` API 建立通信，但绑定的具体目标属性各异（文本绑定至 `text` 字段，而贴图资产通常绑定至 `style.backgroundImage` 样式属性）。

以下代码清晰展示了在 C# 中如何按名称从资产表中提取 `LocalizedTexture` 并将其注入视觉元素的背景贴图样式中：

```csharp
m_LocalizedTexture = new LocalizedTexture()
{
    TableReference = "DemoAssetTable",
    TableEntryReference = "HelloWorld_Icon"
};

m_IconElement = root.Q<VisualElement>("icon hello-world");
m_IconElement.SetBinding("style.backgroundImage", m_LocalizedTexture);
```

### UI Toolkit 中常见的多媒体本地化资产

在 UI Toolkit 项目开发中，你可能会涉足以下几类高频出现的本地化资产类型：

- **本地化纹理（Localized textures）**：适合图标、背景和其他装饰性画面，可直接绑定到可视元素属性，例如 `style.backgroundImage`
- **本地化精灵（Localized sprites）**：较少见，但对自定义组件或基于精灵的画面很有用
- **本地化字体（Localized fonts）**：可切换字体，以支持不同语言所需的文字体系或排版风格
- **本地化对象（Localized objects）**：适合引用需要随 Locale 变化的复杂资源，例如预制体或数据驱动资源

借助 Asset Tables 使用这些资源，就能让 UI 不仅文字，连视觉表现也随当前 Locale 动态适配。

## 《Dragon Crashers》示例中的本地化实战全景

《UI Toolkit Sample —— Dragon Crashers》全景展示了诸多高阶本地化工程技术的深度交融。在设置界面中，你可以通过下拉菜单在支持的语种间自由切换。一旦选定新语言，底层系统便会捕获变动并瞬间全屏响应。

![](media/image122.jpeg)
_从 Language 下拉菜单中选择一种 Locale_

你可以自己探索项目时核对这几项：

- **SettingsScreen 的 Locale 选择**：Settings 界面让用户通过下拉菜单选择 Locale。该 UI 会监听 `LocalizationSettings` 的变化以检测新的 Locale 选择，并随下拉选项变化实时更新。

- **数据绑定手法**：界面混合使用了多种本地化做法。静态属性直接在 UI Builder 里绑定，并保存在 UXML 中。
动态填充的字段则依赖运行时脚本做数据绑定。`SetBinding` 方法把文本属性接到 `LocalizedString` 对象上，保证 UI 能反映当前选中的 Locale。

- **ScriptableObject 里预格式化的 LocalizedString**：部分 ScriptableObject 资源带有预格式化的 `LocalizedString` 属性。例如在 Settings 界面中，Theme 和 Language 下拉字段会根据本地化取值动态重建列表，从而翻译可选选项。
其他如 `RadioButtonGroup` 和自定义 `SlideToggle`，也会通过处理 `StringChanged` 事件对 `LocalizedString` 做预处理。

无论用哪种本地化手法——通过 UXML 做数据绑定，还是用 C# 脚本——UI 都会对 Locale 变化做出实时响应。

可以把本示例项目里的做法当作灵感，用到你自己的 Unity 项目里做本地化界面。把数据绑定和 UI Toolkit 结合起来，就能做出灵活、多语言、随时欢迎全球玩家的 UI。

![](media/image123.jpeg)
_《UI Toolkit Sample —— Dragon Crashers》的更多本地化示例_

# 自定义控件

UI Toolkit 预置了构建常规用户界面所需的完整标准控件库，但你同样可以根据特定游戏玩法的实际诉求，自由打造专属的定制化控件（Custom Controls）。

例如，一个高度定制化的生命值进度条控件：它可以根据当前的生命百分比动态变色，在血量减少时平滑流转插值呈现绿、黄、红的警示渐变；它可以在不同的游戏角色之间即插即用而无需任何额外配置，甚至能轻松平移复用至法力值（Mana）或充能值（Power）的显示。相比 UI Toolkit 标准库中较为朴素的 Slider 基础滑动条，这样一个高内聚的封装控件在视觉表现力与工程复用度上均能带来质的飞跃。

自定义控件允许你将复杂的前端交互与视觉逻辑封装为高内聚、自包含的独立组件，使它们能在界面各处高度复用。设计精良的自定义控件具备抽象度高、边界自治且开箱即用的特点，能极大简化大中型项目的长期维护演进。

> [!CAUTION]
> 在规划自定义控件时，应坚决避免将其与欠缺通用复用价值的特定业务菜单强行耦合，严守通用组件的设计纯粹性。

## `[UxmlElement]` 特性

在 Unity 6 中开发自定义控件，首先需要编写一个继承自 [VisualElement](https://docs.unity3d.com/ScriptReference/UIElements.VisualElement.html) 的新 C# 类（或继承自与目标形态高度贴合的具体子类；例如若想打造一款具备按压反馈的复合按钮，直接继承自 [Button](https://docs.unity3d.com/ScriptReference/UIElements.Button.html) 类即可）。

若要使该自定义控件能直接被 UXML 识别并在 UI Builder 可视化界面中开箱即用，只需为类名标注 `[UxmlElement]` 特性，并确保该类声明为 `public partial class`（公有分部类）：

```csharp
[UxmlElement]
public partial class ExampleElement : VisualElement
{

}
```

自定义控件随后会出现在 UI Builder 的 Library 里，归在 Custom Controls (C#) 分类下。接着你可以把它拖进 UI Builder 的 Hierarchy 窗口。自定义控件会显示在 UI Builder 的 Library 中。

![](media/image125.jpeg)
_自定义控件亮相于 UI Builder 的 Library 组件库面板中_

> 由于视觉元素并非 `GameObject`，它们不具备诸如 `Awake`、`OnEnable`、`OnDisable` 和 `OnDestroy` 等传统的生命周期事件回调。相反，自定义控件的初始化通常在其构造函数（Constructor）中完成。
>
> ```csharp
> [UxmlElement]
> public partial class ExampleElement: VisualElement
> {
>   // Constructor
>   public ExampleElement()
>   {
>       // Initialization
>   }
> }
> ```
> 
> 你也可以将初始化推迟到自定义控件正式被挂接到 UI 面板时再执行。为此，只需注册 [AttachToPanelEvent](https://docs.unity3d.com/ScriptReference/UIElements.AttachToPanelEvent.html) 事件的回调函数。
> 
> 若要监听自定义控件何时从 UI 面板中被移除，则可注册 [DetachFromPanelEvent](https://docs.unity3d.com/ScriptReference/UIElements.DetachFromPanelEvent.html) 事件回调。

## `[UxmlAttribute]` 特性

为自定义控件的属性添加 `[UxmlAttribute]` 特性后，该属性便会呈现在 UI Builder 的 Inspector 中。这允许开发者与美术设计师以所见即所得的可视交互方式配置初始默认参数。借助 `[UxmlAttribute]`，美术师无需修改任何 C# 底层代码即可直接调优控件表现。

将 `[UxmlAttribute]` 特性附加在需要暴露的 C# 属性上即可，亦可通过 `name` 参数自定义其在 XML/Inspector 中的命名规范。

在 Hierarchy 中选中该自定义元素节点，Inspector 即会清晰列出所有暴露的属性供你实时配置。

你可以使用装饰器特性（Decorator Attributes）修饰自定义属性字段，体验与编写传统 `MonoBehaviour` Inspector 属性高度一致的丝滑手感。常用的装饰器包括：`[TextArea]`、`[Tooltip]`、`[Range]`、`[Header]`、`[Min]`、`[Multiline]`、`[Space]` 以及 `[Delayed]` 等。例如，使用 `[Range]` 特性会自动在面板中生成区间滑动条。

![](media/image126.jpeg)
_自定义属性直接呈现在 UI Builder 的 Inspector 中供可视化调优_

```csharp
[UxmlElement]
public partial class ExampleElement : VisualElement
{
    [UxmlAttribute(name: "my-text")]
    public string myStringValue { get; set; }

    [UxmlAttribute]
    public int myIntValue { get; set; }
}
```

在上述范例中，得益于 `name` 参数的显式重载，`myStringValue` 在 Inspector 中显示为 `"My Text"`。在 Hierarchy 中选中 `ExampleElement` 的任意实例，开发者均可直接在 Inspector 中实时修改 `myStringValue` 与 `myIntValue` 的取值。

> [!TIP]
> 在 Unity 6 之前，创建自定义控件需要分别实现 `UxmlTraits` 与 `UxmlFactory` 类，用于手动处理自定义元素的属性注册与对象实例化逻辑。
> 
> Unity 6 通过引入 `[UxmlElement]` 与 `[UxmlAttribute]` 特性彻底颠覆并简化了自定义控件的开发流。这些特性直接将自定义控件及其属性暴露给 UXML 与 UI Builder。这一全新工作流大幅削减了样板胶水代码，使定制与扩展 UI 元素变得前所未有的快捷。

## 实战示例：自定义滑动开关控件

![](media/image127.jpeg)
_以滑动开关（Slide Toggle）为例：一个用于表达布尔值（true/false）状态的仿真物理开关_

相较于千篇一律的标准复选框（Checkbox Toggle），滑动开关不仅具备强烈的物理拨动触觉质感，更能在状态变迁时配合丝滑的位移动画、色彩渐变与动态提示文字，传递出极具现代感的高级交互反馈。

### 声明自定义控件

在 QuizU 官方项目的 **CustomControlsDemo** 场景中，收录了该滑动开关的完整工业级源码实现。打开 `SlideToggle.cs` 脚本即可研读其核心架构：

该滑动开关控件选择继承自最契合的官方基类——在此选用承载布尔值表单字段的 `BaseField<bool>`。通过标注 `[UxmlElement]` 特性将其注入 UXML 与 UI Builder 生态：

```csharp
[UxmlElement]
public partial class SlideToggle : BaseField<bool>
{
    // ...
    [UxmlAttribute]
    public string EnabledText { get; set; } = "Enabled";

    [UxmlAttribute]
    public string DisabledText { get; set; } = "Disabled";

    [UxmlAttribute]
    public Color EnabledBackgroundColor { get; set; } = new Color(0f, 0.5f, 0.85f, 1f);

    [UxmlAttribute]
    public Color DisabledBackgroundColor { get; set; } = Color.gray;
```
控件的内部视觉骨架由底层滑道背景（m_Input）与滑动滑块旋钮（m_Knob）复合而成，样式由 USS 类精确修饰。
```csharp
    public SlideToggle(string label) : base(label, new VisualElement())
    {
        AddToClassList(ussClassName);

        m_Input = this.Q(className: BaseField<bool>.inputUssClassName);
        m_Input.AddToClassList(inputUssClassName);
        m_Input.name = "input";

        m_Knob = new VisualElement();
        m_Knob.AddToClassList(inputKnobUssClassName);
        m_Knob.name = "knob";
        m_Input.Add(m_Knob);

        labelElement.name = "label";
        labelElement.text = (value) ? "enabled" : "disabled";
```
通过事件处理来响应点击、按键和导航事件，从而支持多种方式切换其状态。

```csharp
        // ...
        RegisterCallback<ClickEvent>(evt => OnClick(evt));
        RegisterCallback<KeyDownEvent>(evt => OnKeydownEvent(evt));
        // ...
    }

    static void OnClick(ClickEvent evt)
    {
        var slideToggle = evt.currentTarget as SlideToggle;
        slideToggle.ToggleValue();
        evt.StopPropagation();
    }

    static void OnKeydownEvent(KeyDownEvent evt)
    {
        var slideToggle = evt.currentTarget as SlideToggle;
        if (slideToggle.panel?.contextType == ContextType.Player) return;

        if (evt.keyCode == KeyCode.KeypadEnter || evt.keyCode == KeyCode.Return || evt.keyCode == KeyCode.Space)
        {
            slideToggle.ToggleValue();
            evt.StopPropagation();
        }
    }
```
开关被用户切换时，标签和背景色会自动更新，从而给出视觉反馈。

这里用 `SetValueWithoutNotify` 更新开关的视觉状态，且不触发 `ChangeEvent`。因为该方法是在值变化时内部调用的，UI 能正确更新，又不会陷入无限更新循环。
```csharp
    public override void SetValueWithoutNotify(bool newValue)
    {
        base.SetValueWithoutNotify(newValue);
        m_Input.EnableInClassList(inputCheckedUssClassName, newValue);
        m_Input.style.backgroundColor = newValue ? EnabledBackgroundColor : DisabledBackgroundColor;
        labelElement.text = (value) ? EnabledText : DisabledText;
    }
}
```

在上述实现中，每当用户拨动开关时，文字标签与滑道背景色均会自动响应刷新，带来极强的视觉反馈。

此处重写 `SetValueWithoutNotify` 是一处关键的架构细节：它允许我们在控件内部自如刷新视觉状态，而绝对不会向外误发 `ChangeEvent` 广播。这确保了在数据驱动更新时，UI 能精准重绘而彻底阻断无限循环递归调用。

前往 **CustomControlsDemo** 场景运行体验该控件：点击鼠标或敲击键盘上的 Enter / Space 键，即可直观拨动开关。伴随清脆微动效，底色与文字标签行云流水般实时联动。

在 Inspector 中，你可以直接为开启状态（Enabled）与关闭状态（Disabled）配置专属的文字字面与底色。

![](media/image128.jpeg)
_在 Inspector 中微调滑动开关的提示文案与状态配色_

### 调用与组装 SlideToggle 控件

编译通过后，该自定义滑动开关即可像标准 UI 元素一样在项目的任意 UXML 中调用。以下代码展示了如何在 `MonoBehaviour` 业务脚本中挂接 `SlideToggle`，用以控制全局游戏静音开关：

```csharp
public class MuteAudioToggle : MonoBehaviour
{
    [SerializeField] AudioSettingsSO m_AudioSettingsSO;
    [SerializeField] UIDocument m_Document;

    void OnEnable()
    {
        var root = m_Document.rootVisualElement;
        SlideToggle slideToggle = root.Q<SlideToggle>("master-audio-toggle");
        if (slideToggle != null)
        {
            // 依据当前音频数据状态初始化开关的值
            slideToggle.value = !m_AudioSettingsSO.IsMasterMuted;

            // 监听开关变动事件，动态同步写回音频系统数据
            slideToggle.RegisterValueChangedCallback(evt => 
            {
                m_AudioSettingsSO.IsMasterMuted = !evt.newValue;
            });
        }
    }
}
```

在此案例中，`SlideToggle` 已经作为预设节点组装在现有 UXML 文档中。`MonoBehaviour` 仅需通过名称在视觉树中查询索引到它，随后使用 `RegisterValueChangedCallback` 建立监听通信，便轻松实现了 UI 与音频配置资产的数据联动。

鉴于 `SlideToggle` 是高度解耦独立的纯 C# 自定义元素，它能够胜任游戏全生命周期的任何布尔开关诉求。例如在[《Dragon Crashers》示例项目](https://assetstore.unity.com/packages/essentials/tutorial-projects/dragon-crashers-ui-toolkit-sample-project-231178?srsltid=AfmBOoqA2Wc-O_SUJZitEq3RljmBSbtkpSkVqTb-DhG9G_XsLEnXagbe#reviews)中，正是利用类似的滑动开关来实现帧率（FPS）实时监控面板的显示与隐藏。

![](media/image129.jpeg)
_《UI Toolkit Sample —— Dragon Crashers》中应用的高风格化开关控件_

针对本项目的个性化审美定制 `SlideToggle`——它尤其契合画面画质设置、音效控制或核心玩法偏好设置等场景。一次潜心封装，终身多处复用。

完整实现请参阅 QuizU 项目中的 `SlideToggle.cs` 脚本。

## 拓展更多自定义控件的思路

若 UI Toolkit 原生库中暂未收录你所需的特定交互形态，果断运用上述机制动手造轮子。以下经典方向值得借鉴：

- **生命值/法力值复合进度条**：游戏中的生命、魔力、耐力数值受玩法深刻影响，是自定义控件的天然主战场。暴露最大值、当前值与状态区间阈值等 `[UxmlAttribute]`，并配合类型转换器挂接平滑色彩渐变。
- **星级评价控件（Rating Stars）**：类似于分段式进度条，用于呈现离散的整数等级（例如通关三星结算）。外层容器内部由多个子星形图标构成，根据数值动态切换点亮与熄灭状态。在 Inspector 中暴露最大星数上限，并允许策划自定义贴图。
- **标签页切换容器（Tab View）**：在单个窗口内部快速切换不同子视图的经典范式。外层封装横向标签导航条与动态内容区域，每个标签页封装为按钮级元素，支持在运行时通过 API 动态增删标签。

请时刻铭记：在绝大多数自定义控件中，均可叠加 USS Transitions 过渡动画，为微交互注入灵动光彩。借助自定义控件，玩家将在你的游戏中尽享丝滑惬意的点击、拖拽、缩放与切换。

我们很期待看到你用它们做出什么。

# 性能优化

构建复杂精妙的游戏 UI 往往意味着需要管理庞大的屏幕元素层级树。当成百上千个元素同时处于活跃状态时，会带来严峻的技术挑战。即便是最细微的性能损耗，在运行时也会累积成掉帧或微卡顿（Stutters/Hitches），从而对玩家的核心游戏体验造成负面影响。

好消息是，绝大多数此类挑战都可以通过针对性的性能优化迎刃而解。尽管 Unity 6 对 UI Toolkit 进行了重大底层重构，带来了卓越的开箱即用性能，但若要打造真正高效极致的用户界面，依然离不开开发者的悉心调优。

大部分优化工作主要聚焦于两点：**彻底消除不必要的额外开销**，以及**竭尽所能减少 Draw Call（Draw calls）**。接下来，让我们深入探索在 Unity 6 中优化 UI Toolkit 的实用秘籍，助力你充分压榨其技术潜能。

## 更新机制

![](media/image131.jpeg)
_视觉树包含多种更新机制_

视觉树内置了多种更新机制，用于在运行时响应样式、布局或内容的变动。这些更新机制中的任何一项都会对性能产生深远影响。下表系统梳理了各项机制的触发时机及其对性能的具体影响：

| 更新机制（Update mechanism） | 说明（Description） | 触发时机（When it happens） | 性能影响（Performance impact） |
| :--- | :--- | :--- | :--- |
| **样式解析（Style resolution）** | 通过应用 USS 选择器与样式规则，计算并裁定元素的最终呈现外观。 | 当样式类或样式属性发生改变时触发，例如动态添加样式类或修改颜色值。 | 庞大或深层嵌套的层级结构会显著加剧该计算开销。务必尽量减少高频变动。 |
| **布局重新计算（Layout recalculation）** | 调整元素的尺寸与空间位置，以精准适配 UI 层级体系。 | 当元素的尺寸、位置或对齐方式发生改变时触发，例如面板缩放或移动元素。 | 频繁的布局重算极其耗费 CPU 算力。建议在制作动效时优先使用 Transform 变换，而非直接修改布局位置属性。 |
| **顶点缓冲区更新（Vertex buffer updates）** | 更新用于渲染 UI 元素的几何拓扑形状，例如矩形网格或圆角倒角。 | 当元素的几何拓扑发生改变时触发，例如添加圆角倒角或修改边框宽度。 | 更新顶点缓冲区属于重度资源消耗型操作。应极力避免频繁改动几何形态。 |
| **渲染状态变更（Rendering state changes）** | 切换绘制元素所需的底层 GPU 渲染状态，例如纹理贴图与混合模式（Blending modes）。 | 由遮罩或独立散图等打断合批（Batching）的特性所触发。 | 过度频繁的状态切换会急剧推高 CPU 提交开销。建议通过合批技术以及严控独立贴图与遮罩数量进行深度优化。 |

当然，上述操作的具体性能开销，直接取决于你在运行时修改 UI 元素的频次与波及广度。

## 元素批处理

![](media/image132.jpeg)
_打断合批会大幅恶化性能表现_

在渲染用户界面时，屏幕上的每个视觉元素都需要转化为指令提交并发送给 GPU 执行。UI Toolkit 通过**批处理（Batching，即合批）**技术对这些 Draw Call 进行深度优化。合批机制将具备相同 GPU 管线状态要求的视觉元素组织合并在一起，使其能够在单次操作中被 GPU 批量处理。批处理大幅消减了 CPU 与 GPU 之间的跨总线通信开销，其原理与 3D GameObject 中的 [Draw call 批处理](https://docs.unity3d.com/Manual/DrawCallBatching.html)高度一致。

为了实现高效合批，相邻元素必须共享相同的 GPU 状态——包括完全相同的 Shader、纹理贴图、网格数据以及其他 GPU 专有渲染参数。例如，一连串使用相同字体和样式的文本元素可以被完美合并进同一个批次中。

然而，若在这些文本中间强行穿插插入了一张图像，由于贴图渲染状态突变，系统将被迫中断当前批次并为新贴图开辟新的批次。

每一次类似的合批“打断（Break）”，都会引入额外的 CPU 提交开销。为了捍卫高帧率，在搭建 UI 布局与层级时，必须有意识地最小化此类打断。

鉴于每个批次都需要向 GPU 提交一个或多个 Draw call，总体批次数越少，通常意味着更轻的 CPU 负担与更出色的运行帧率。

接下来，我们将系统探讨如何极致精简 UI 的批次数量，实现稳如磐石的高性能表现。

## 顶点缓冲区

在 UI Toolkit 中，顶点缓冲区（Vertex Buffers）负责在显存中存储渲染 UI 所需的基础几何体顶点数据。当 `UIDocument` 在运行时创建面板（Panel）时，它会预先分配一个专属的顶点缓冲区来承载所有视觉元素。可以将该缓冲区形象地视作视觉元素的“堆内存分配器”，当有新元素动态加入 UI 时，系统从中按需切分显存。

如果 UI 元素的几何顶点总数超出了该顶点缓冲区的容量上限，系统将不得不临时追加分配新的缓冲区。这会导致原本连贯的合批被无情撕裂割裂，大幅激增 Draw call 数量，并最终拉低渲染帧率。

为了根治这一隐患，你可以在 `Panel Settings` 资产中主动调优 **Vertex Budget（顶点预算）**，显式设定初始顶点缓冲区的预留容量大小。该属性的默认值为 0，代表交由 Unity 引擎在运行时全自动估算分配。然而，对于元素密集的重度复杂 UI，人工介入将其调大，往往能以极小的显存代价彻底杜绝动态扩容引发的合批碎裂，立竿见影地削减 Draw call。

本示例 UI 容纳了海量元素，超出了单块默认缓冲区的容量。[Frame Debugger](https://docs.unity3d.com/Manual/FrameDebugger.html) 清晰显示它耗费了 2 个 Draw call 而非理想的 1 个。

![](media/image133.jpeg)
_这个 UI 需要不止一次 draw call_

![](media/image134.jpeg)
_提高 Vertex Budget 可能会减少 draw call 次数_

将 Vertex Budget 适度调大至 20,000 个顶点，帧缓冲区便能将所有 UI 元素完美打包进单个 Draw call 中。仅仅修改一项参数，便让整套界面的能效产生质的飞跃。

![](media/image135.jpeg)
_合理调配 Vertex Budget 成功将 Draw Call 压缩收敛为 1 个_

对于重度大型 UI，手动增加顶点预算是减少 Draw Call 的经典神技，但亦须警惕过度盲目预分配带来的显存浪费。建议结合 Frame Debugger 与 [Unity Profiler](https://docs.unity3d.com/Manual/Profiler.html)，精准找寻显存占用与 Draw call 数量之间的最优平衡点。

## Uber Shader 与 8 张贴图上限

UI Toolkit 将所有 UI 渲染能力高度整合收敛进单个功能强大的“Uber Shader”中。它摒弃了依赖繁复 Shader 变体的旧模式，而是利用 GPU [动态分支（Dynamic Branching）](https://docs.unity.com/en-us/engine/6000.0/manual/materials-and-shaders/shaders/writing-custom/shader-writing/sl-multiple-program-variants/shader-conditionals-choose-a-type)在运行时智能裁决最优渲染通路。这大幅消除了频繁切换 Shader 带来的严重 CPU 峰值，尽管分支运算会在 GPU 侧带来极其微小的Shader 周期开销。

赋予该 Shader 统治级性能的核心王牌，在于它**支持在同一个绘制批次中并发捆绑至多 8 张独立纹理**。这意味着即便相邻元素引用了彼此不同的贴图，只要总数不超过 8 张，它们依然能够被合并进同一个 Draw call 中一并交付 GPU 渲染！下图展示了一套由 8 张不同纹理拼装而成的复合 UI 界面：

![](media/image136.jpeg)
_该示例 UI 同时引用了 8 张不同的贴图_

![](media/image137.jpeg)
_强大的“Uber Shader”仅用 1 个 Draw Call 便将 8 张纹理一次性绘制完毕_

如 Frame Debugger 所证实，Unity 凭借 Uber Shader 将引用了多达 8 张贴图的界面在单次 Draw call 中一气呵成完成绘制。

然而，一旦引用的纹理总数突破了 8 张的硬性上限，批处理系统将被迫分崩离析，不得不分裂拆解为多个批次分别提交，开销骤增：

![](media/image138.jpeg)
_贴图数量突破 8 张上限后，合批瞬间破裂，Draw Call 数量急剧反弹飙升_

为了攻克这一物理瓶颈，UI Toolkit 提供了多项纹理调优战术。例如，将零散碎图集中归并烘焙进图集（Atlases）中，能从根本上将活动纹理总数严格控制在安全阈值之内，永葆高能效合批。

## 动态纹理图集

在多张散图之间频繁交替切换会无情撕裂 UI Toolkit 的合批流水线，推高 Draw call 并拖垮帧率。化解该难题的标准工业级秘籍正是**图集化（Atlasing）**——将多张小图在显存中拼板烘焙为单张大图。

如果你熟悉 [2D Sprite Atlas](https://docs.unity3d.com/6000.0/Documentation/Manual/sprite/atlas/atlas-landing.html)，你已经掌握了一门极具杀伤力的性能绝技。通过在离线期将散图打包进 Sprite Atlas，Unity 在渲染时会将其视作单张宏观纹理，消灭批次中断。2D Sprite Atlas 与 UI Toolkit 原生无缝兼容，是处理固定静态 UI 资产的绝佳首选。

然而，Sprite Atlas 亦存在与生俱来的局限：它完全无法处理游戏运行时动态下载或程序化生成的未知图片，且需要开发人员在编辑器期投入额外的时间精力进行排版布局。

![](media/image139.jpeg)
_《Dragon Crashers》示例项目应用了 2D Sprite Atlas_

![](media/image140.jpeg)
_在 Frame Debugger 里使用 Dynamic Atlas Viewer_

UI Toolkit 的动态纹理图集（dynamic texture atlas）会把多张图有效合并成一张纹理，从而减少纹理状态切换。你可以在 Panel Settings 里配置图集，并在 Dynamic Atlas Viewer（位于 UI Toolkit Debugger 窗口）中查看图集布局。

> [!Warning]
> 注意：如果 UI 变化很大（例如一段时间里不断添加、移除大量纹理），图集可能会碎片化。这时可用 [ResetDynamicAtlas API](https://docs.unity3d.com/ScriptReference/UIElements.RuntimePanelUtils.ResetDynamicAtlas.html) 把图集恢复到初始状态。

另外，UI Toolkit 里可以同时使用 2D Sprite Atlas 和动态纹理图集。Sprite Atlas 适合静态、预先定好的内容；动态图集更适合 UI 内容由运行时驱动的情况。

## 遮罩与裁剪

UI Toolkit 深度借助 GPU 模板缓冲区（Stencil Buffer）来构建遮罩——即圈定 UI 元素的可见区域并隐藏多余边缘。由于模板缓冲区直接归属于底层 GPU 渲染状态的一部分，改变遮罩配置极易强行打断合批。

更为严峻的是，层级嵌套的遮罩会成倍放大复杂度：每增加一层深度的嵌套遮罩，模板缓冲区就必须额外记录并追踪更多的中间状态，使 GPU 开销呈指数级攀升。

UI Toolkit 支持两大流派的遮罩技术：

- **矩形裁剪遮罩（Rectangular-based masking）**：纯矩形遮罩完全基于 Shader 的 Viewport 裁剪指令执行，全程不涉及任何 GPU 状态切换，能够完美延续既有批次！由于它彻底摒弃了模板缓冲区，因此开发者可以无视深度限制随心所欲地多层嵌套矩形遮罩。
- **圆角及复杂曲面遮罩（基于模板缓冲区 Stencil Buffer）**：对于带有圆角倒角或任意复杂异形几何的轮廓遮罩，必须动用 Stencil 模板缓冲区参与深度测试，这极易在每个遮罩交界处切断合批。该技术至多支持 7 层嵌套深度。

![](media/image141.jpeg)
_纯矩形遮罩与高开销圆角遮罩的技术对比_

针对遮罩性能优化的黄金法则：

- **矩形优先**：只要视觉上允许，坚决优先选用纯矩形遮罩，规避昂贵的模板缓冲区运算。
- **扁平化层级**：全力压缩遮罩的嵌套深度。将遮罩层级在树状结构中尽量拍平，显著缩减模板重算负担。
- **父级收拢**：尽可能在顶层父级容器上施加单层统摄性的大遮罩，严禁在底层数十个子元素上各自独立滥用微型小遮罩。
- **Mask Container 提示**：当复杂的立体嵌套遮罩确实无法规避时，为容器赋予 **Mask Container** 使用提示（Usage Hint），指导引擎对模板状态初始化链路进行深度调优。但切记克制使用，谨防其反向割裂合批。

![](media/image142.jpeg)
_在属性中合理配置 Mask Container 使用提示_

最终，请务必在 Frame Debugger 中进行实机复盘，确保优化举措真正稳固了合批流水线。

## 动画与过渡

![](media/image143.png)
_对变换（Transform）属性而非布局属性制作动画_

虽然 UI Toolkit 的 USS 过渡提供了简洁的属性动画，但修改尺寸（Size）或位置（Position）等布局属性可能会触发开销高昂的布局重新计算。为了优化动画并降低性能开销，可以采用以下几种策略。

首先，优先使用基于变换（Transform）的动画，而非修改布局属性。不要对 `width`、`height`、`top` 或 `left` 等属性制作动画，而是改用 `translate`、`scale` 或 `rotate` 变换。这些操作会直接在 GPU 上处理，避免触发重新计算布局，从而带来更流畅的动画效果。

你还可以为需要制作动画的视觉元素启用[使用提示（Usage Hints）](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.VisualElement-usageHints.html)。**`DynamicTransform`** 提示会指示 UI Toolkit 在 GPU 上处理位置和变换更新，从而绕过开销高昂的顶点数据重新计算。

对于包含多个动画子元素的父容器，**`GroupTransform`** 提示可以显著降低开销。它仅对父元素应用单次变换，再由 GPU 高效地传播给所有子元素，从而优化大型元素组的动画性能。

![](media/image144.jpeg)
_每个视觉元素均可配置 Usage Hints_

此外，作为一般性原则，应避免在动画过程中于大型层级结构内通过切换样式类来修改样式。更改样式类可能会触发大范围的样式重新计算，在复杂 UI 结构中尤为明显。建议直接通过内联属性修改来更新样式，以最大限度降低计算开销。

最后，使用 Unity 的 Frame Debugger 监控动画性能。借助该工具，你可以验证上述优化是否按预期生效。

## 运行时数据绑定

Unity 中的运行时数据绑定确保 UI 元素自动反映底层数据的变化，从而简化了 UI 更新流程。这免去了手动更新的繁琐操作，使 UI 开发更加高效且易于维护。

以下技巧可用于进一步优化这一过程：

### 属性包与源码生成

**属性包（Property Bag）** 是一种伴生对象，用于高效地遍历和操作某个类型的数据。默认情况下，Unity 会在首次访问某个类型时通过[反射](https://docs.unity3d.com/6000.0/Documentation/Manual/dotnet-reflection-overhead.html)生成属性包。虽然反射方式很方便，但由于它采用延迟生成机制——仅在属性包尚未注册时才执行——因此会引入少量的运行时开销。

为了提升性能，你可以为属性包启用[代码生成](https://learn.microsoft.com/en-us/dotnet/csharp/roslyn-sdk/#source-generators)。只需为类型标记 [`[Unity.Properties.GeneratePropertyBag]`](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Unity.Properties.GeneratePropertyBagAttribute.html) 特性，并确保所在程序集也已标记启用代码生成。这样 Unity 就会在编译时生成并注册属性包，从而消除运行时的反射开销。更多详情请参阅 [Property Bags 官方文档](https://docs.unity3d.com/6000.0/Documentation/Manual/property-bags.html)。

[GeneratePropertyBag](https://docs.unity3d.com/6000.0/Documentation/Manual/property-bags.html) 特性用于优化整个类型，而为单个属性添加 [CreateProperty](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Unity.Properties.CreatePropertyAttribute.html) 特性则能让 Unity 在编译时生成绑定代码。这消除了通过运行时反射来发现和连接属性的需求，确保数据绑定更快速、更高效。

在许多情况下，单独使用 `[CreateProperty]` 就足以优化运行时数据绑定。但如果该类型还需要额外优化（例如高效序列化，或频繁遍历其全部属性），将 `[CreateProperty]` 与 `[GeneratePropertyBag]` 结合使用可以获得最佳的综合性能。

### 变更追踪

运行时数据绑定提供了两个接口，用于优化数据绑定的更新频率：

- [`IDataSourceViewHashProvider`](https://docs.unity3d.com/ScriptReference/UIElements.IDataSourceViewHashProvider.html)：该接口提供基于哈希的相等性检查，确保仅在数据发生实质性变化时才更新绑定。
- [`INotifyBindablePropertyChanged`](https://docs.unity3d.com/ScriptReference/UIElements.INotifyBindablePropertyChanged.html)：该接口仅在特定属性值发生变化时触发更新。

这些接口对于复杂 UI 尤其有价值，能够在数据未发生实质性变化时避免不必要的更新。

以下 ScriptableObject 示例展示了这些优化的实现方式：

```csharp
[CreateAssetMenu(fileName = "CarData", menuName = "Scriptable Objects/CarData"), GeneratePropertyBag]
public class CarData : ScriptableObject, INotifyBindablePropertyChanged, IDataSourceViewHashProvider
{
    private long _version;
    [SerializeField, DontCreateProperty] string _name;
    public event EventHandler<BindablePropertyChangedEventArgs> propertyChanged;

    [CreateProperty]
    public string Name
    {
        get => _name;
        set
        {
            _name = value;
            _version++;
            Notify();
        }
    }

    void Notify([CallerMemberName] string property = "")
    {
        propertyChanged?.Invoke(this,
            new BindablePropertyChangedEventArgs(property));
    }

    public long GetViewHashCode() => _version;
}
```

该示例类使用 `[GeneratePropertyBag]` 在编译时生成属性包，并使用 `[CreateProperty]` 优化 `Name` 属性的运行时数据绑定。

为了实现变更追踪，它实现了 `INotifyBindablePropertyChanged` 接口。每当 `Name` 更新时，`Notify` 方法就会触发 `propertyChanged` 事件，向 UI 发送变更信号并通知所有监听器。

该类同时实现了 `IDataSourceViewHashProvider` 接口。`GetViewHashCode` 方法返回一个带版本号的哈希值，每当 `Name` 发生变化时该版本号都会递增，从而便于检测更新。

## 显示和隐藏元素

在隐藏 UI 元素时，仅仅修改不透明度（Opacity）或将其移出屏幕之外，并不总是性能最优的做法。即使处于隐藏状态，这些元素依然会参与布局计算、样式更新和数据绑定操作，从而可能影响性能。

UI Toolkit 提供了几种不同的元素隐藏方式，各自存在不同的权衡，详见下表总结。

![](media/image145.jpeg)
_使用不同方法切换元素的显示与隐藏_

在隐藏 UI 元素时，将不透明度设为 0 或将其移出屏幕外，会使元素对 GPU 和布局系统依然保持可见，带来中等到高昂的渲染开销。这些方法适合用于过渡动画，但不会降低内存或布局开销。

将元素的 `visible` 属性设为 `false` 可以阻止渲染，但仍将其保留在布局中。这是一种折中方案，可在暂时隐藏元素的同时占用 Stencil（模板缓冲区）内存。

若想获得更高的性能，将 `style.display` 属性设为 `DisplayStyle.None` 可以完全停止渲染与布局更新。不过，在重新将该元素切换回显示状态时，也会产生重新计算布局的开销。

对于不常出现的元素（例如对话框或设置面板），只需使用 `RemoveFromHierarchy` 将其从层级中移除即可降低持续开销。但需要注意，重新添加该元素时会产生较高的性能峰值，因为此时必须完全重建布局。

请根据元素需要切换显隐的频率选择合适的方法，在短期渲染需求与长期性能之间做好权衡。

## 过度绘制

UI Toolkit 在渲染元素时会带有透明通道，当元素相互重叠时可能会导致严重的过度绘制（Overdraw），因为每个像素都可能被多次处理。在 UI Toolkit 的 Uber Shader 下，这种开销尤为显著，它会为每一层重叠元素增加着色复杂度。堆叠多层透明或半透明元素会进一步影响性能。

以下策略有助于减轻过度绘制带来的性能影响：

- 使用 `style.display = DisplayStyle.None` 彻底隐藏元素，而不要使用 `style.opacity = 0`（后者仍会将其作为透明对象进行渲染）。
- 不要将多个元素层层堆叠在一起，应移除或隐藏任何已被完全遮挡的元素。
- 处理可滚动内容时，通过 `ListView` 实现虚拟化（Virtualization）。`ListView` 能够高效地仅渲染屏幕上当前可见的元素。
- 还可以设置 `style.overflow = Overflow.Hidden`，将内容裁剪在指定区域内，减少可视边界之外的不必要渲染。

## 内存管理

USS 和 UXML 文件会直接引用字体、纹理以及其他资产。加载这些文件会将所有被引用的资产一并载入内存，从而可能增加内存占用。下图展示了一个示例 USS 所引用的资产：

![](media/image146.jpeg)
_USS 文件引用资产的示例_

这些资产一旦被导入加载，即使尚未实际使用也会立即占用内存。如果资产管理不当，很容易造成内存利用率低下。

为了优化资产使用，可以考虑以下策略：

- **使用 AssetBundles 或 Addressables**：尽可能只加载特定 Scene 或上下文所需的 UI Document 和样式表，这有助于将内存消耗控制在合理范围内。
- **在不需要时卸载资产**：当某个 UI 元素或文档不再使用时，先调用 `RemoveFromHierarchy` 将其从层级中移除，再通过 `Addressables.Release` 或 `AssetBundle.Unload(true)` 将其卸载，以释放内存供其他操作使用。
- **复杂 UI 按需选择性加载**：将大型 UXML 或 USS 文件拆分为更小、模块化的模板（`VisualTreeAsset`），并按需动态加载。仅加载可见元素所需的资源有助于保持较低的内存占用。

## 性能分析工具

Unity 提供了多种工具来帮助你识别并解决应用程序中的 UI 性能问题。

[Unity Profiler](https://docs.unity3d.com/Manual/Profiler.html)、[UI Toolkit Debugger](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-ui-debugger.html) 和 [Frame Debugger](https://docs.unity3d.com/Manual/FrameDebugger.html) 是诊断性能问题的必备工具。它们可以帮助你分析 Draw call、批次（Batch），以及布局重新计算、样式更新和顶点缓冲区变更等高开销操作。

若想以更细的粒度查看 UI 变更，可以使用 Panel Settings 中的 [`SetPanelChangeReceiver`](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/UIElements.PanelSettings.SetPanelChangeReceiver.html) 方法。它允许你监听 UI 的变更并追踪其来源。虽然该方法仅限于 Unity 编辑器与开发构建（Development Build）中使用，但非常适合用来排查可能引发卡顿的具体 UI 行为。

以下示例脚本展示了如何记录 UI 的每一次变更：

```csharp
using UnityEngine;
using UnityEngine.UIElements;

public class PanelChangeReceiver : MonoBehaviour, IDebugPanelChangeReceiver
{
    [SerializeField] PanelSettings m_PanelSettings;

    void Awake()
    {
        m_PanelSettings.SetPanelChangeReceiver(this);
    }

    void OnDestroy()
    {
        m_PanelSettings.SetPanelChangeReceiver(null);
    }

    public void OnVisualElementChange(VisualElement element, VersionChangeType changeType)
    {
        Debug.Log($"{element.name} {changeType}");
    }
}
```

只需将该脚本挂载到 GameObject 上，并在 Inspector 中指定 `PanelSettings` 即可。每当视觉元素发生变化（例如布局、样式或变换）时，`OnVisualElementChange` 方法都会被触发并在 Console 窗口输出日志信息，帮助你准确掌握当前 UI 究竟是哪一部分发生了修改。

## Unity 6 性能提升

Unity 6 引入了大量性能改进，以确保在编辑器和运行时环境中都能获得流畅且响应迅速的体验：

- **事件分发（Event dispatching）**：事件分发规则已得到简化，不仅更易于理解，速度也提升了一倍。
- **网格生成增强（Mesh generation enhancements）**：核心改进包括针对经典元素几何体引入基于 Job 系统的几何体生成、将矢量 API 迁移至原生实现，以及实现文本生成并行化。
- **自定义几何体 API（Custom Geometry API）**：全新的公共 API 使开发者能够以同等水准的性能生成自定义几何体，从而构建高度优化的 UI 组件。
- **深层层级布局性能（Deep Hierarchy Layout Performance）**：改进后的布局计算缓存机制显著提升了深层层级结构中的性能，带来更流畅的用户体验。
- **面向大型数据集优化的 TreeView（Optimized TreeView for Large Datasets）**：此前在处理大型数据集时效率偏低的 `TreeView` 控件，现已针对 Entities 引入了全新的高性能后端。

### 更多性能优化资源

- [Unite 2024：使用 UI Toolkit 获取最佳性能](https://www.youtube.com/watch?v=bECmaYIvZJg&t=2131s)
- 电子书：[*《Unity 游戏性能分析终极指南》*](Ultimate%20Guide%20to%20Profiling%20Unity%20Games/Translated/Ultimate_Guide_to_Profiling_Unity_Games.md)（[官方页面](https://unity.com/resources/ultimate-guide-to-profiling-unity-games)）
- 电子书：[*《Optimize your game performance for mobile, XR, and the web in Unity》*](https://unity.com/resources/mobile-xr-web-game-performance-optimization-unity-6)
- 电子书：[*《在 Unity 中优化主机和 PC 的游戏性能》*](Optimize%20your%20game%20performance%20for%20consoles%20and%20PCs%20in%20Unity%20Unity%206%20edition/Translated/Optimize_your_game_performance_for_consoles_and_PCs_in_Unity_Unity_6_edition_e-book.md)（[官方页面](https://unity.com/resources/console-pc-game-performance-optimization-unity-6)）

# 高级开发者与美术师资源

![](media/image148.png)

你可以从 [Unity 最佳实践中心](https://unity.com/how-to)下载更多面向高级 Unity 开发者与创作者的电子书。这里提供 30 多本由行业专家、Unity 工程师与技术美术师撰写的指南，涵盖使用 Unity 工具集与系统高效开发的最佳实践。

你也可以在 [Unity 博客](https://blogs.unity3d.com/)、[Unity Discussions](https://forum.unity.com/)、[Unity Learn](https://learn.unity.com/) 以及 **#unitytips** 上获取实用技巧、最佳实践与最新动态。
