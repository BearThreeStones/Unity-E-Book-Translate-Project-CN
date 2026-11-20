# Unity 用户界面设计与实现（2021 LTS 版）

![](media/image1.jpeg)

---

# 引言

![](media/image3.jpeg)
_Moonloop Games LLC 出品的[《Hauntii》](https://www.moonloop.games/hauntii)（2022 年）：完美融入游戏氛围与艺术风格的 UI 设计范例_

最优秀的用户界面，往往是让人不易察觉的。

用户界面（UI）是任何游戏中至关重要的组成部分。设计得当，它能如行云流水般隐于无形，与应用程序完美融为一体；反之，若设计拙劣，则会令玩家倍感困扰，极大地削弱游戏体验。

扎实的图形用户界面（GUI）是游戏视觉风格的自然延伸。现代玩家渴望精致、直观且与应用程序无缝结合的 GUI。无论是展示角色的关键属性，还是呈现游戏世界的经济体系，界面都是玩家获取核心信息的首要门户。

随着 UI 变得越来越复杂，其背后的设计艺术亦水涨船高。UI 设计主要依赖两类专业人员：

- **UI 美术师（UI Artist）**：熟练掌握设计、色彩、形状、字体排版以及布局的基础法则。他们针对游戏世界的目标受众展开设计，凭借对细节的敏锐洞察力打造出“像素级完美（pixel perfect）”的界面。
- **UX 设计师（UX Designer）**：专注于研究用户行为以及终端用户的广泛需求。UX 设计师把控人机交互的整体方式，构建导航流程，旨在让交互体验尽可能直观而愉悦。

这些岗位与 2D 或 3D 美术师、策划紧密协作。正是通过这种跨职能合作，才诞生出更强大、更高效的 UI。

在本指南中，我们将展示 UI 美术师与设计师如何在 Unity 中构建更出色的界面。如果你的专业背景是平面设计或数字内容创作（DCC）工具，你将学习如何将创意构想导入并落地到 Unity 的 UI 系统中；如果你是一位希望进一步探索界面开发的程序员，本指南也将帮助你运用 Unity 现有的 UI 工作流全面施展设计才华。

本电子书涵盖了 Unity 中现有的两套 UI 系统的工作流程，但核心重点是面向 Unity 2021 LTS 及更高版本的 Unity UI Toolkit。UI Toolkit 是一套统一的功能、资源与工具集合，用于跨广泛的游戏应用程序和编辑器扩展构建自适应 UI。我们全新发布的[官方示例项目](https://assetstore.unity.com/packages/essentials/tutorial-projects/ui-toolkit-sample-dragon-crashers-231178?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)（灵感源自此前的《Dragon Crashers》演示）将全方位展示如何在运行时 UI 中发挥 UI Toolkit 的强大能力。

让我们正式启程。

> ## 贡献者
> 
> 本书以及 UI Toolkit 官方示例项目的核心贡献者包括：
> - **Michael Desharnais**：Ludia 首席 UI 美术师。
> - **Wilmer Lin**：资深 3D 与视觉特效美术师、开发者兼教育家。
> - **Eduardo Oriz**：Unity 高级内容营销经理、平面设计师兼独立游戏开发者。
> 
> 其他重要贡献者包括：
> - **Benoit Dupuis**：Unity UI Toolkit 团队高级技术产品经理。
> - **Antoine Lassauzay**：Unity UI Toolkit 团队高级工程经理。
> - **Christo Nobbs**：精通 Unity 系统游戏设计的资深技术游戏设计师。
> - **Stefania Valoroso**：UI Toolkit 团队高级产品设计师。

---

# UI 与游戏设计

![](media/image4.jpeg)
_Bossa Studios 出品的[《I Am Fish》](https://resources.unity.com/games/i-am-fish-case-study?ungated=true)（2021 年）中的叙事性 UI（Diegetic UI）设计范例：玻璃鱼缸出现裂纹，直观表示玩家当前的生命值偏低_

首先，让我们探讨用户界面如何融入更宏大的游戏设计蓝图。在本节中，资深游戏设计师兼[《The Unity Game Designer Playbook》](http://resources.unity.com/games/game-designer-playbook?ungated=true?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)特约作者 Christo Nobbs 将深入剖析 UI 与游戏设计之间的交织关系。

## 打造身临其境的沉浸式体验

成功的游戏往往具备极强的沉浸感。无论是虚拟现实（VR）模拟游戏，还是移动端角色扮演游戏（RPG），出色的作品都能将我们带入另一个奇妙的世界。

沉浸感的营造需要 UI 与游戏设计之间达成微妙的平衡。UI 必须具备实用功能，同时又不能脱离游戏的整体艺术风格与核心定位。其秘诀在于：**在恰当的情境下选用恰当的 UI**。

当玩家拾取物品或击败敌人时，是否应当在屏幕上弹出图标提示？还是说这样会分散注意力？弹出的提示框若放置不当，是否会破坏玩家当下的沉浸体验？作为 UI 设计师与美术师，这些都是你在游戏宏观语境下必须审慎思考的问题。

当前的一大设计趋势是[叙事性 UI（Diegetic UI）](https://en.wikipedia.org/wiki/Diegesis)。如今的游戏玩家早已对血条、菜单等传统的非叙事性 UI（Extra-diegetic UI）习以为常，将其视为电子游戏媒介的固有约定。这些 UI 本质上是贴在“第四面墙”上用于与用户沟通的人造工具；而叙事性 UI 则恰恰相反，它们深植于游戏的故事情节与叙事脉络之中，直接让游戏世界本身的组成元素承担用户界面的职能。

想象一下：在一段经过精心编排的 Timeline（时间轴）剧情动画中，游戏角色拔出了已经打空的弹匣——这一生动的角色动作，便足以彻底取代屏幕抬头显示（HUD）上的数字弹药计数器。

![](media/image5.jpeg)
_由 Visceral Games 开发、Electronic Arts 发行的[《Dead Space 3》（死亡空间 3，2013 年）](https://www.ea.com/en-gb/games/dead-space/dead-space-3)：玩家角色的生命体征直接显示在背部的脊椎装甲上，即使在最激烈的战斗场景中也清晰可见_

[《Dead Space》（死亡空间）系列](https://en.wikipedia.org/wiki/Dead_Space_%28series%29)常被誉为叙事性 UI 的典范之作。在游戏中，玩家身穿一套科幻求生宇航服，而整套游戏的 UI 逻辑正由此生发：宇航服的全息投影模块将游戏内的数据面板与背包物品投射于角色身前，脊椎护甲上的彩色灯条则巧妙兼作生命值指示器。其最终呈现出的效果，便是一套天衣无缝地融入世界观与叙事主线的内嵌式 UI。

在 iRacing.com Motorsport Simulations 开发的赛车竞速游戏[《iRacing》](https://www.iracing.com/)中，极其逼真的车载仪表盘指示灯能够实时呈现车辆受损状况，且受损会真实影响车辆的操控性能。玩家完全通过视听感知线索（而非屏幕上生硬闪烁的暗角特效或悬浮 HUD 图标）来直观判断赛车发生了故障。

反之，若一款游戏的沉浸感过于压抑浓烈，设计师同样可以留出“解压出口”。例如，恐怖游戏可以通过暂停菜单为玩家提供一个心理上的“安全屋”按钮，在惊悚场景过于刺激时主动打破沉浸，给予喘息之机。

成熟的设计师深知，UI 必须与游戏的整体基调浑然天成。界面必须干净整洁、清晰易读且契合所处场景。借助当今强大的硬件性能，你完全能够打造出兼具高级感与叙事表现力的高水准 UI。

![](media/image6.jpeg)
_Valve 与 Hidden Path Entertainment 出品的[《Counter-Strike: Global Offensive》（CS:GO，2012 年）](https://store.steampowered.com/app/730/CounterStrike_Global_Offensive/)，图片由 interfaceingame.com 提供：观战模式下的赛前界面详尽展示了双方队伍阵容、经济状况与武器储备、小地图及比分，同时附带被观战玩家的数据与实时观众人数_

## 第四面墙

在光谱的另一端，诸如《Counter-Strike: Global Offensive》（CS:GO）、《Overwatch》（守望先锋）以及《League of Legends》（英雄联盟）等强竞技性游戏，则高度依赖全方位的信息收集界面。这类游戏所采用的 HUD 必须极度高效，全心全意为竞技对局提供辅助支持。在此类场景下，叙事性 UI 往往适得其反，而主动打破“第四面墙”反而能带来更出色的竞技游戏体验。

由于玩家非常清楚自己正在参与一场精心规划的竞技对抗，界面能够有力地协助他们评估局势：剩余时间、队员名册、生命体征、小地图战况等。从某种意义上说，这就像是在观看一场体育赛事直播，转播界面的各项数据实时为观众呈现动态战况。

无论是标示队友方位，还是穿透掩体高亮敌方玩家轮廓，这些 UI 都能显著提升战术与策略决策深度。它们还能为玩家营造悬念、增强代入感。正是得益于强大的 UI 系统，在一场在线对局失利后转为观战视角，有时竟能获得与亲自上场不相上下的观赏乐趣。

![](media/image7.jpeg)
_Wargaming 出品的[《World of Tanks》（坦克世界，2010 年）](https://worldoftanks.eu/)：玩家坦克被击毁后，仍可借助丰富的 UI 元素继续全程追踪战场动态_

在《World of Tanks》（坦克世界）中，每辆坦克上方都会浮现出空间定位 UI，向玩家传递队友与敌方的关键信息，包括玩家昵称、坦克层级、剩余血量以及车型图标。HUD 上的积分槽、导航指示器与小地图均保持了极度凝练、直接的视觉语言。

通过与游戏设计师的紧密协作，你能够更深入地把握游戏的核心 UI 需求。游戏玩法的本质，在于为玩家提供挑战与磨炼玩家技巧之间维持动态平衡。在理想状态下，这种平衡应当始终穿行在**心流通道（Flow channel）**之中（参见下方图表）。

![](media/image8.jpeg)
_[“技能与挑战（Skills vs Challenges）”坐标图](http://whats-in-a-game.com/controlling-flow/)揭示了游戏设计中的黄金平衡点_

如果设计向任意一端过度倾斜，就有可能让玩家感到厌烦。为了缓解枯燥感，可以适度精简辅助 UI 元素并提高挑战难度，迫使玩家在没有过多外部指引的情况下凭借自身思考解开谜题、克服关卡。

反之，如果游戏难度过高，则会导致玩家产生焦虑与挫败感。此时，增设合理的引导 UI 能够有效消除疑惑，让游戏的认知复杂度重回健康轨道。

不妨将 UI 视作一种引导游戏平稳驶入心流通道的调控装置。界面绝不能平白耗费用户的宝贵时间；它必须清晰无误地传达核心内容（例如配装方案、生命值等），而不掺杂任何多余的干扰元素。在产品迈向最终发行的过程中，你的设计师往往需要经历大量的迭代打磨。请放手将剩下的探索与乐趣留给玩家和游戏玩法本身。

> [!TIP]
> **关于 UI 文本的设计建议**
> 
> 在界面中适当减少冗余文本，有助于进一步提升玩家的专注度。对图标造型、字体选择与排版布局进行微调，都能深远地影响游戏整体节奏。在适宜场景下尽量减少文字量，还能显著降低后续多语言本地化翻译的难度。
> 
> 欲了解更多关于 UI 文本排版的专业技巧，推荐观看 Joseph Humfrey 在 2018 年 GDC 上的专题演讲[《Designing text UX for effortless reading》](https://www.youtube.com/watch?v=x4G8UNiE560)。

## UI 设计模式

对于当今的界面设计师而言，拥有极其庞大的成熟游戏案例库可供借鉴学习。你可以通过 [Game UI Database](https://www.gameuidatabase.com/index.php) 网站展开深入探索。这是一个规模庞大、支持多维度检索的专业图库，允许你按 HUD 元素、界面类型、艺术风格与特定功能进行精细筛选。善用该网站，你可以细致研磨数百款商业发售游戏的各级菜单与画面细节。

![](media/image9.jpeg)
_Game UI Database 网站首页及检索界面_

另一个极其出色的参考资源是 [Interface in Game](https://interfaceingame.com/games/)。该网站汇聚了海量的实际游戏 UI 动态视频切片。你可以按平台和游戏类型自由浏览各类作品。需要为某些视觉动效或 UI 交互细节寻找灵感？在这里你几乎总能找到极具价值的实机参考。

随着你研究的商业游戏界面越来越多，你会开始察觉出明显的规律——尤其是在特定游戏品类（Genre）之中。例如在第一人称射击游戏（FPS）中，玩家本能地预期生命值数据会陈列在屏幕底端。由于无数经典大作都沿用了这一布局，它几乎已经演化为行业公认的设计范式。

在设计 UI 时，准确捕捉所处游戏类型的视觉语言至关重要。如果你正在研发一款 RPG 游戏，不妨仔细观察同类成熟 RPG 如何呈现背包道具栏、技能树、角色升级等界面。打造让玩家感到熟悉和亲切的界面结构，能让他们无需经历学习成本便能迅速融入游戏世界。

UI 设计模式绝非凭空产生。它们是整个行业长年累月共同沉淀演进的智慧结晶。前人已经摸索出了已被市场验证的可行解，而全新的设计大多建立在既有的成熟典范之上。积极吸取这些过往的设计决策，不仅能为你节省海量的摸索时间，更能完美契合玩家对游戏视觉与交互模式的天然预期。

> [!TIP]
> **拓展阅读：UI 设计模式**
> 
> 欲深入探究 UI 设计模式的最佳实践，推荐阅读由 Double Eleven 资深 UI 美术师 Edd Coates 撰写的专栏文章[《Best practices for designing an effective user interface》](https://www.gamesindustry.biz/articles/2021-03-04-best-practices-for-designing-an-effective-video-game-ui)。

---

# UI 开发与实现流程

![](media/image10.jpeg)
_打造优秀的 UI 是一项跨团队的紧密协作——例如以 UI 交互为核心玩法的手机游戏[《Trivia Crack 2》](https://unity.com/case-study/trivia-crack-2?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)（2018 年）_

用户界面的开发是一项需要多个专业领域创作者通力配合的系统工程，大家围绕共同的愿景并肩作战。这通常是一个伴随一系列阶段性里程碑、不断迭代演进的过程。

在整个研发链路中通常涉及众多的利益相关者。在大型团队中，UI 美术师需要与策划、美术总监以及 UI 程序员密切协同；而在中小型团队中，部分岗位职责则会相互重叠。

![](media/image11.jpeg)
_中型游戏工作室常见的 UI 开发时间线与里程碑流程规划_

UI 开发的核心任务通常可划分为以下三大阶段：
1. **通过线框图（Wireframing）进行 UI 原型设计**
2. **UI 美术资产的创意制作**
3. **在游戏引擎中最终实现与装配 UI**

## 线框图设计

在线框图绘制阶段，UI 团队会与游戏设计团队紧密配合，梳理并规划游戏每一个界面的内容与交互逻辑。在大型项目中，这一职责通常由具备深厚 UX 设计经验的游戏策划承担；而在中小型团队中，该工作往往直接落在 UI 美术师肩上。

![](media/image12.jpeg)
_在 [Miro](https://miro.com/) 中为 Unity 演示项目绘制的 UI 流程初期草图：当前市面上有众多出色的在线线框图设计工具，例如 [Figma](https://www.figma.com/)、[Justinmind](https://www.justinmind.com/)、[Proto.io](https://proto.io/) 以及 [Moqups](https://moqups.com/) 等_

该阶段的核心目标是与策划团队对每一项游戏功能的原型愿景保持完全对齐。此时需要逐一验证每个屏幕上的交互功能，并仔细梳理界面的导航跳转逻辑（Navigation flows），确保玩家不会困在某个无法退出的菜单层级中。

正如游戏开发中的绝大多数决策一样，UI 的底层架构深度取决于游戏最终运行的目标平台。因此，在制作周期的最初阶段就必须明确目标设备：
- 这是一款移动端游戏吗？
- 期望玩家以横屏（Landscape）还是竖屏（Portrait）模式体验？
- 项目计划支持的最低硬件配置规格是什么？

厘清这些问题后，你便能确立一套作为基准的屏幕分辨率。在此基础之上，便可以从容规划所有游戏界面的布局结构。

![](media/image13.jpeg)
_在研发早期就必须充分考虑玩家在目标设备上的操控方式。[维基百科的智能手机对比列表](https://en.wikipedia.org/wiki/Comparison_of_high-definition_smartphone_displays)中收录了海量不同规格的机型参数供参考_

在此阶段，你还必须深入考虑玩家与设备的物理交互习惯。例如，预判他们握持设备时的手势与触控盲区：
- **移动端游戏**：玩家主要通过手指点击触屏。这意味着关键的交互 UI 应当尽量靠近屏幕两侧（横屏模式）或屏幕底端（竖屏模式），以便大拇指能够轻松触达。
- **主机平台游戏**：玩家通常使用手柄手柄（Controller）进行操作。这往往需要在屏幕下方陈列专门的手柄按键提示菜单，并同时兼顾鼠标操作的映射支持。

这些考量细节都将直接指导你的线框图绘制。

![](media/image14.jpeg)
_[Innersloth](https://www.innersloth.com/) 出品的《Among Us》（太空狼人杀，2018 年）是一款采用 Unity 开发并完美适配移动端、PC 与主机全平台的代表作品_

线框图阶段会迫使你审视每个 UI 元素的尺寸大小。在移动游戏开发中，这一点尤为关键，因为所有文字与图标都必须在狭小的手机屏幕上保证清晰易读。部分线框图设计软件（如 Adobe XD、Figma 和 Miro）支持将设计原型直接推送到移动设备上进行实机预览，这能帮助你快速检验交互手感在手机或平板电脑上的真实表现。

![](media/image15.jpeg)
_在 UI Toolkit 示例项目中，基于《Dragon Crashers》演示的美术资产，在 Adobe XD 中搭建线框图以测试导航跳转流并同步团队反馈_

## UI 美术资产创作

与游戏设计中的其他要素一样，UI 美术的开发同样遵循由浅入深、循序渐进的演进节奏。下文将逐一解析各阶段的核心工作。

### 情绪板

在创意初期，你需要从各类优秀作品与参考资料中搜集概念艺术和灵感素材。情绪板（Moodboard）将这些零散的素材拼接汇集成一幅视觉拼贴画，作为帮助整个研发团队拉齐审美基准的出发点。

设计的灵感来源十分广泛，可以源于平面设计海报、一部电影的视效风格，甚至是某种实体消费品的工业设计。情绪板的核心职责在于探索并确立色彩基调、整体风格、字体排版以及宏观布局。

常用的本地情绪板软件包括 [PureRef](https://www.pureref.com/)、[Mural](http://mural.ly/)、[Matboard](https://www.behance.net/gallery/21923391/The-Matboard) 和 [Evernote](https://evernote.com/)；在网络灵感图库方面，推荐深度浏览 [Behance](https://www.behance.net/)、[Game UI Database](https://www.gameuidatabase.com/)、[Dribble](https://dribbble.com/) 或 [Pinterest](https://www.pinterest.com/)。

![](media/image16.jpeg)
_使用 [Go Moodboard](http://www.gomoodboard.com/boards/HpIMCs7U/share) 搭建的情绪板设计范例_

### UI 视觉原型与字体排版

确立视觉基调后，你便可以将 UI 主题方案应用到一系列具有代表性的关键游戏画面中，模拟其在实际游戏语境下的视觉状态。此时的美术素材无需达到最终工业级精度，但整套界面应当具备足够的打磨水准，以便直接用于向真实玩家展示测试。

在确立 UI 风格的同时，务必将其与游戏整体的美术指导方针紧密结合。请时刻牢记：**UI 是游戏品牌形象与整体视觉美学中不可分割的重要组成部分**。

如果正在开发一款画风可爱的三消休闲游戏，采用手绘插画风格的 UI 会十分贴切；而对于一部写实风格的硬核科幻第一人称射击游戏，极简冷峻的扁平化界面则更能契合氛围。你可以横向对比同类型的成熟产品，以此作为关键视觉锚点。

![](media/image17.jpeg)
_UI Toolkit 官方示例项目沿用了中世纪魔幻题材放置类 RPG 原版演示《Dragon Crashers》的世界观美术资产_

在设计时应尽量精简多余的图形杂质，使关键文本与功能图标能一目了然。合理的**视觉层级（Visual Hierarchy）**应当能够自然引导玩家的视线，直达每个界面中最重要的核心信息。毕竟，一套优秀的用户界面既要赏心悦目，更要承担起指引玩家行动的使命。

各个平台间资产尺寸与交互方式的天然差异同样需要重点关注：
- 在 PC 桌面端，按钮配置悬停状态（Hover）非常自然；但在移动触屏上则完全不存在悬停手势。
- 在手持触屏设备上，按钮或拨动开关（Toggle）的点击判定区域必须足够宽大，确保手指能够舒适点击且不会遮挡周围其他信息；而这种考量在精准的鼠标光标操作下则截然不同。

![](media/image18.jpeg)
_视觉层级设计范例：通过采用极具视觉冲击力的行动号召（Call-to-Action）设计（如鲜艳的绿色购买按钮），能让关键操作在画面中脱颖而出。在此处，购买按钮的层级显然高于道具本身的名称展示_

在确定 UI 风格时，必须时刻保持优化意识。切忌在项目中无节制地导入几十张超大尺寸的高清纹理。你的 UI 必须具备极速的加载响应与出色的运行时性能。

![](media/image19.jpeg)
_在大型横幅装饰背景上运用轴对称设计，在面板边框上采用九宫格切图（9-slicing）拉伸，能大幅削减纹理所占用的显存空间_

尽量以最少的纹理资产搭建整套界面。Unity 为此提供了诸如**平铺贴图（Tiling）**以及**[九宫格拉伸（9-slice stretching）](https://docs.unity3d.com/Manual/9SliceSprites.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)**等原生能力。在绘制界面原型时，请充分考虑这些引擎特性的应用，巧妙利用拉伸渐变条或平铺图案填充留白区域。在大型对称构图中巧妙利用镜像对称，能瞬间将贴图尺寸直接砍半。

![](media/image20.jpeg)
_在为移动设备设计包含繁多元素的密集界面时需格外审慎。将设计原型直接置于实机真实屏幕上进行前置预览，能帮助你精准校正元素尺寸_

最后，务必将绘制好的设计原型放到与最终游戏体验完全一致的目标屏幕上进行实操验证，并基于真实反馈持续调整优化。

在设计原型时常用的 DCC 工具包括：[Adobe Photoshop](https://www.adobe.com/products/photoshop.html)、[Adobe Illustrator](https://www.adobe.com/dk/products/illustrator.html?mv=search&mv=search&sdid=KCJMVLF6&ef_id=CjwKCAjwjZmTBhB4EiwAynRmD4duRo1YGRKuxm3eIBhuDlfjuYlJDl7tDSJLuB0C8ji-07xoEVd-RhoC0rMQAvD_BwE:G:s&s_kwcid=AL!3085!3!340839992152!e!!g!!illustrator!1480122684!60147185994&gclid=CjwKCAjwjZmTBhB4EiwAynRmD4duRo1YGRKuxm3eIBhuDlfjuYlJDl7tDSJLuB0C8ji-07xoEVd-RhoC0rMQAvD_BwE)、[Affinity Photo](https://affinity.serif.com/en-gb/photo/)、[Affinity Designer](https://affinity.serif.com/en-gb/) 以及 [Krita](https://krita.org/en/)。在搜寻字体资源时，推荐查阅 [Dafont](https://www.dafont.com/)、[Google Fonts](https://fonts.google.com/)、[Typodermic Fonts](https://typodermicfonts.com/public-domain/) 和 [WhatFontIs](https://www.whatfontis.com/) 等专业字库网站。

### UI 风格指南

正如每个专业研发团队都会沉淀游戏设计文档（GDD）与技术架构文档（TDD）一样，我们强烈建议为项目建立并长期维护一份 **UI 风格指南（UI Style Guide）**。这份文档提炼并规范了产品的 UI 设计精髓，确保项目中所有在岗美术师以及新入职成员在视觉表现上保持高度统一。

风格指南还可以为后续向游戏中增添新界面确立明确的工程规则。例如，它可以严谨定义主色板与辅助色板、获准使用的字体家族（涵盖字号阶梯与字重排版规范），并系统归纳各级弹窗、按钮、开关和图标控件的标准外观与交互状态。

在 [Behance](https://www.behance.net/) 上，你可以找到大量由一线美术师分享的顶级游戏 UI 风格指南范例，例如[《League of Legends》（英雄联盟）](https://www.behance.net/gallery/57207157/League-of-Legends-In-Game-UI-Style-Guide-2016?tracking_source=search_projects%7CGame%20UI%20style%20guide)、[《Apex Legends Mobile》（Apex 英雄手游）](https://www.behance.net/gallery/139505201/APEX-Legends-mobile-MOBA-game-UI-concept-design?tracking_source=search_projects%7CGame%20UI%20style%20guide)、[《Doom》（毁灭战士）](https://www.behance.net/gallery/43401251/DOOM-id-Software-%28published-by-Bethesda-Softworks%29)以及[《Days Gone》（往日不再）](https://www.behance.net/gallery/82390101/DAYS-GONE-UI-DESIGN)等。

![](media/image21.jpeg)
_Behance 上的优秀 UI 风格指南案例分享，涵盖[《June’s Journey》](https://www.behance.net/gallery/59043919/Junes-Journey)、[《Bounzy! mobile》](https://www.behance.net/gallery/67432489/Bounzy-Mobile-Game)以及[《Battle Tanks》](https://www.behance.net/gallery/99404721/Battle-Tanks)_

### UI 资产生产与准备

这是 UI 生产阶段耗时最漫长的环节：你需要对美术素材进行深度加工，使之符合技术规范，将其逐一导入游戏引擎，并持续打磨最终成品。所有资产都必须严格遵循项目的像素分辨率预算、纹理内存配额以及文件目录组织规范。

将视觉元素精简提炼至最纯粹的原子状态。例如，在静态设计稿中剔除占位文字，为游戏运行时由程序动态赋值的实时文本留出空间。充分考虑资产的复用性：通用的按钮底框、弹窗背景框、通用对话框等均可提炼为共享资产；而像特定道具图标这样的独立元素，则应拆分为独立的精灵资产单独导出。

![](media/image22.jpeg)
_UI Toolkit 官方示例项目《Dragon Crashers》在 Project 视图与 Inspector 中展示的最终成品资产目录结构_

> [!TIP]
> **关于视觉元素缩放的建议**
> 
> 纯色渐变或模糊半透明等背景元素，即使放大至超过 100% 的原始尺寸显示，也不会明显失真；然而，边缘极其锐利或包含丰富细节的高清图标，一旦放大超过约 115%，画面就会立刻出现明显的像素锯齿感。

![](media/image23.jpeg)
_在 Unity 中结合 UI Toolkit 与 UI Builder 装配 UI 图形界面_

## 引擎内 UI 装配与落地

在 Unity 中落地实现 UI 的具体方式因团队规模而异：在大型团队中，这通常是一项专业化细分任务，由专属的 UI 开发工程师全职负责；而在中小型团队中，UI 美术师往往会直接参与引擎内的搭建工作。

### 功能灰模验证

在早期原型阶段，对 UI 进行灰模搭建（Grey-boxing）与关卡设计中的“白模打样”如出一辙。其核心目标在于快速搭建出界面的粗略骨架，并将其与底层游戏逻辑初步贯通。

通常建议直接在游戏引擎内开展 UI 灰模搭建，这需要反复实验与调整。通过灰模测试，能以最低成本验证菜单导航流程是否顺畅，并及早暴露潜在的排版冲突与布局隐患。

![](media/image24.jpeg)
_使用 Unity 内置的 ProBuilder 工具对关卡进行灰模搭建_

### 占位素材

在预制作（Preproduction）阶段，原型需要能够大致代表最终游戏成品的临时资产，以便向团队与投资人验证关键里程碑。

你可以直接复用团队过往项目中的成熟资产，或引入第三方外部资源作为临时占位符。Unity Asset Store 提供了海量开箱即用的优质 [GUI 皮肤](https://assetstore.unity.com/2d/gui?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)、[图标包](https://assetstore.unity.com/3d/gui?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)、[字体](https://assetstore.unity.com/2d/fonts?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)和[辅助工具](https://assetstore.unity.com/tools/gui?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。如果需要填充排版假字，亦可借助各类在线 [Lorem Ipsum 文本生成工具](https://loremipsum.io/ultimate-list-of-lorem-ipsum-generators/)。

| ![](media/image25.jpeg) | ![](media/image26.jpeg) |
| :---: | :---: |

_利用 Unity Asset Store 中的占位资产加速原型构建：左图为 [MobStudios](https://assetstore.unity.com/publishers/44448?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 出品的整套游戏 GUI 皮肤；右图为 [Rexard](https://assetstore.unity.com/publishers/13229?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 出品的装备与技能图标包，本示例项目亦选用了该资产_

### 资产导入与工程规范

当美术素材定稿后，便可以将其正式批量导入 Unity 工程中。团队成员之间必须预先就资产导入的技术标准、命名规范（Naming Conventions）以及资源目录存放结构达成共识。

Unity 提供了多款强大的内置工具来大幅加速这一导入流，包括：[Sprite Editor（精灵编辑器）](https://docs.unity3d.com/Manual/SpriteEditor.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)、[PSD Importer](https://docs.unity3d.com/Packages/com.unity.2d.psdimporter@6.0/manual/index.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)、[AssetPostProcessor](https://docs.unity3d.com/ScriptReference/AssetPostprocessor.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)、[Presets（导入预设）](https://docs.unity3d.com/Manual/Presets.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)以及 [Sprite Atlas（精灵图集）](https://docs.unity3d.com/Manual/class-SpriteAtlas.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。[下一章](#资产准备)将对这些工具展开深度解析。

![](media/image27.jpeg)
_使用 Sprite Atlas（精灵图集）将多个分散的独立 Sprite 打包整合到单张大纹理中，以大幅降低渲染 Draw Call、优化运行性能_

### 在引擎中搭建 UI

在 Unity 中，目前存在两套用于构建运行时界面的系统：
- **Unity UI（uGUI）**：随 Unity 4.6（2014 年底）推出，基于 GameObject 体系构建。
- **UI Toolkit**：全新的现代化 UI 系统，可与 Unity UI 在同一工程中协同并存。

两套系统均为面向 UI 美术师打造的所见即所得（WYSIWYG）方案，但存在一些显著差异：

| 比较维度 | Unity UI (uGUI) | UI Toolkit |
| :--- | :--- | :--- |
| **系统本质** | 基于 GameObject 的传统 UI 系统 | 受 Web 前端技术启发的现代 UI 系统 |
| **核心工作流** | 所有的 UI 元素均为挂载在 Canvas GameObject 下的子对象。使用 **RectTransform** 组件定义相对于父级的位置、锚点与尺寸缩放。 | 使用 UXML 文件定义 UI 的层级结构，使用 USS 文件定义样式规范。UXML 文件（又称视觉树 Visual Tree）通过挂载到 GameObject 上的 **UIDocument** 组件在 Game 视图中呈现。 |
| **创作工具** | 在 Scene 视图中直观排版，在 Hierarchy 窗口中创建 UI GameObject 并通过嵌套构建布局组（Layout Groups）。 | 使用 UI Builder 可视化工具，以直观所见即所得的方式创作由 UXML 和 USS 文件构成的 UI Toolkit 界面。 |
| **样式与复用** | 使用预制件（Prefabs）与嵌套预制件（Nested Prefabs）将相同的样式应用到多个 UI 元素；可在 Scene 视图中直接覆盖预制件设置。 | 使用选择器（USS 样式表）定义样式并批量应用于多个视觉元素（VisualElement）。亦可在视觉树元素上使用内联样式（Inline Styles）实现特定样式覆盖。 |
| **核心优势** | 与 Unity 其他系统（如动画系统 Animation、GameObject 体系、3D 空间定位等）具有天生的深度集成能力。 | 卓越的渲染性能（保留模式 retained-mode 渲染）；复杂 UI 的高度可扩展性；高度灵活的自定义材质与主题支持；横跨编辑器扩展与运行时 UI；支持无纹理矢量化界面。 |
| **最适场景** | 适合深度融入游戏世界的 3D 界面（如 3D 空间角色头顶飘字、受物理系统驱动的 UI 组件）或轻量定制元素。 | 强烈推荐用于全屏覆盖式菜单、HUD 抬头显示、复杂交互面板以及自适应屏幕界面的开发。 |

UI Toolkit 与 Unity UI 可以在同一个 Unity 项目中完美并存、协同工作。我们建议团队采取渐进式的过渡策略：逐步引入 UI Toolkit，帮助 UI 美术师逐渐熟悉其工作流；随后在保持原始 UI 设计规范的前提下，分阶段将占位素材替换为最终的正式资产。

![](media/image28.jpeg)
_在编辑器中通过传统方式编辑 Unity UI（左）与使用 UI Builder 构建 UI Toolkit 界面（右）的工作流对比_

### UI 交互与输入响应

完成界面排版后，需要为 UI 控件注入基础的交互逻辑。Unity 中的两套系统在输入事件的处理机制上截然不同：

- **Unity UI**：输入机制依赖 [Unity Event System](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/EventSystem.html)。例如，**Button** 控件暴露了一个 `OnClick` 回调事件列表，允许在 Inspector 中直观绑定内置功能或自定义脚本方法。
该系统在编辑器内操作直观，对美术师极为友好，非常利于快速原型搭建；但由于任何团队成员均可直接在场景对象上修改事件绑定，在多人协作时极易引发场景或预制件的版本合并冲突（Merge Conflicts）。
- **UI Toolkit**：提供了一套功能完备的底层[事件系统（Event System）](https://docs.unity3d.com/2020.1/Documentation/Manual/UIE-Events.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)，将用户的物理输入精准分发至对应的视觉元素（VisualElement）。程序通常在 C# 脚本中注册所需事件的回调函数。例如，调用 `myVisualElement.RegisterCallback<MouseDownEvent>(myFunction)` 即可在玩家鼠标点击该元素时触发指定的 `myFunction`。从架构上看，UI Toolkit 将**业务功能实现**与**UI 视觉设计**彻底解耦。
这种分离清晰界定了程序员与 UI 美术师的职责边界，使各自团队能专注于自己的专业领域。尽管 UI 美术师通常无需亲自编写事件回调代码，但理解这一流程有助于搭建功能清晰的灰模原型，以便顺畅向 UI 程序员交接。

![](media/image29.jpeg)
_左图：通过 Unity Event System 在 Inspector 中将脚本方法绑定到 Unity UI GameObject；右图：在 UI Toolkit 中通过 C# 注册视觉元素的回调监听_

### UI 可用性测试

你的按钮交互反馈足够明显吗？玩家能直观明白下一步该点击哪里吗？商城界面能否激发玩家的购买欲？这些问题的答案往往不是凭借直觉就能预知的，必须通过严格的实机**可用性测试（Playtesting）**来寻找答案。

行业中有多种数据分析工具可以辅助追踪玩家的操作行为。现代技术（如[眼球追踪技术（Eye Tracking）](https://tryevidence.com/blog/eye-tracking-and-video-games-research/)）能够精确记录玩家在 HUD 或菜单界面的视觉注视热区与停留时长。

通过深入分析玩家的交互轨迹，团队能够总结出客观的可用性趋势，明确哪些交互流存在阻碍并加以迭代改良。常用的专业测试服务平台包括 [PlaytestCloud](https://www.playtestcloud.com/)、[Antidote](https://antidote.gg/)、[Steam Playtest](https://partner.steamgames.com/doc/features/playtest) 以及 [Playtesting.Games](https://www.playtesting.games/)。

### 市场宣发与在线运营 UI

根据团队与工作室的规模，UI 美术师在研发期可能还需要协同支持市场宣发素材的制作。一旦游戏正式上线运营，其商业化表现将直接决定发行团队后续在市场推广与长线运营上的资源投入。对于表现优异的成功作品，游戏企业通常会组建常设的专项 UI 团队，持续为游戏开发新功能界面、推出赛季活动包装并不断优化玩家体验。

![](media/image30.jpeg)
_Dream Games 出品的消除爆款《Royal Match》在游戏内 UI、商店促销宣传图以及在线运营活动中始终保持高度一致的标志性视觉美学（图片来源于该游戏 App Store 商店主页及 Facebook 账号）_

---

# 资产准备

绝大多数 UI 设计工作都是在 Unity 之外的 DCC（数字内容创作）软件中完成的。本章将全面介绍准备 UI 美术资产并将其导入 Unity 的常规管线。

## 目标屏幕分辨率

一旦着手绘制界面原型，务必第一时间在绘图软件中设定好目标分辨率，以避免日后推倒重做。

业内常见的优秀实践包括：

- **以目标设备所支持的最高分辨率绘制美术资产**：例如，如果计划支持高达 4K 的画面规格，就应直接将 4K 设为你的基准工作分辨率。
- **让所有资产遵循统一的基准分辨率**：如有需要，后续可在适配低分辨率屏幕时按比例统一缩小。

如果你习惯使用矢量图形进行设计，后续调整资产尺寸时的困扰会相对较少。即便如此，仍应尽量围绕固定的**参考分辨率（Reference Resolution）**开展工作，以确保每件资产之间具备正确的相对尺寸比例。无论采用何种矢量工具，你最终依然需要将矢量图形导出为光栅化（位图）格式，方可用于 UI 系统。

虽然 UI Toolkit 对矢量格式的原生支持仍在初期开发阶段，但目前已作为一种可选格式（在图像格式选项下）提供。然而，光栅图像（Sprite 与 Texture）在今天仍然是两大 UI 系统推荐使用的图像格式。

切忌在位图资产创建完成后再进行拉伸放大，这会导致像素锯齿与画面模糊，从而降低视觉品质。正确的做法是：**始终从支持的最高分辨率开始绘制，随后在从图形软件导出时按需缩小**（参见下文的[从 DCC 工具中导出图形资产小节](#从常用-dcc-工具中高效导出图形)）。

![](media/image31.jpeg)
_以目标分辨率绘制视觉原型：对比 Unity Game 视图（左）与 Photoshop 原始画布（右）_

## Unity 中的 Sprite 分辨率规范

在绝大多数情况下，你的 UI 图形资产都会通过 Unity UI 或 UI Toolkit 直接渲染在屏幕空间（Screen Space）中。虽然它们无需遵循适用于 3D 物体的 Unity 世界物理缩放比例，但仍将充分借助 2D **Sprite Editor（精灵编辑器）**来配置额外的视觉呈现与性能参数。

### Unity 单位

在为游戏世界设计元素时，善用 Unity 的场景网格（Grid）有助于在各个 Sprite 之间保持严谨一致的摆放位置与视觉体感。

![](media/image32.jpeg)
_2D 模式下的网格设置：图中的木桶精灵尺寸约为 1×1 Unity 单位_

Unity 单位（Unity unit）代表 **Scene 视图**中网格的一个标准方格。你可以认定 1 个 Unity 单位等于现实世界的 1 米（1 m）。这一物理参考对于 Unity 的物理系统尤为关键。

在整个游戏中应尽量保持尺度的一致性。例如，玩家角色的正常身高应当在 0.5 到 2 个 Unity 单位之间。如果角色和物体相比其他视觉元素过大或过小，极易导致异常的 Transform 数值并引发物理计算问题。

如果在使用 Unity UI 时采用了 **World Space UI**（世界空间界面，例如角色头顶悬浮的血条），需要确定它契合 2D 资产缩放比例还是 3D 世界缩放比例。详见[创建 World Space UI 官方指南（Creating a World Space UI）](https://docs.unity3d.com/2020.1/Documentation/Manual/HOWTO-UIWorldSpace.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。

### 2D 摄像机与 Sprite 尺寸匹配

去除 3D 透视可以大幅降低处理 2D Sprite 的心智负担。2D 游戏中最常采用的是**正交摄像机（Orthographic Camera）**。

首先确立主场景的通用缩放比例，包括玩家角色、敌人、可收集物品和关卡陷阱障碍。随后通过观察名为 **Size** 的正交属性来确认摄像机的视野范围，该属性代表从屏幕中心到屏幕顶部的距离（以 Unity 单位计）。将该值乘以 2 即可得到屏幕完整的垂直高度。

![](media/image33.jpeg)
_正交摄像机的尺寸是从屏幕中心到屏幕顶部的距离（屏幕的完整垂直高度即为 2 倍的正交尺寸）_

如果正交摄像机的 Size 属性设为 5，其垂直**视场角（Field of View / FOV）**便等于 10 个单位。如果你面向的目标分辨率是 4K（3840×2160），那么屏幕（或摄像机视野）的高度即为 2160 像素。通过一个极为简明的公式，即可计算出美术资产需要达到多少每单位像素数（PPU）才能精准匹配该分辨率：

$$	ext{最大垂直分辨率} \div (	ext{正交摄像机 Size} 	imes 2) = 	ext{Sprite 的 PPU}$$

在本例中：$2160 	ext{ 像素} \div 10 	ext{ 单位} = 216 	ext{ PPU}$。这意味着游戏中的每个 Sprite 都需要将 PPU 设为 216，方可在原生 4K 分辨率下呈现出清晰锐利的画面。

![](media/image34.jpeg)
_为 Sprite 设置 PPU_

这看似简单直接，但如果游戏设计中允许摄像机拉近或推远，你就必须将其考虑在内。例如，若允许摄像机拉近至最小正交 Size 为 3，则 PPU 必须相应提升至 360（即 $2160 \div (3 	imes 2) = 360$）。

> [!TIP]
> **关于 PPU 数值的建议**
> 
> 在确定了游戏的 PPU 数值后，建议在你的图形绘制软件中将网格大小直接设为该数值，以便在创作时直观参照其在 Unity 中的实际尺寸与缩放体感。

![](media/image35.jpeg)
_在 Affinity Photo 中将网格设置为与游戏 PPU 完全匹配_

你并不需要死守这些死板的数值。在许多情况下，通过采用略低于理论建议值的 Sprite 分辨率，往往可以有效节省大量的内存开销。

务必在目标设备上实测游戏，确认你的 Sprite 是否拥有充足的 PPU。很多时候，盲目使用超高分辨率资产带来的视觉收益并不明显。

请将宝贵的绘制工时与设备显存留给更核心的要素——如主角、关键视觉特效或高频 UI。对于移动设备而言，安装包体积（Build Size）至关重要，因此请仔细排查哪些边缘资产可以通过适当降分辨率来大幅节省资源（更多细节可阅读关于 [2D 资产分辨率选择的官方博客（Choosing the resolution of your 2D art assets）](https://blog.unity.com/technology/choosing-the-resolution-of-your-2d-art-assets?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)）。

| ![](media/image36.jpeg) | **2D 游戏美术、动画与光照指南**<br>*(2D game art, animation, and lighting for artists)*<br><br>2D 游戏正大放异彩。硬件性能、图形渲染与游戏开发软件的飞速演进，使得在 2D 游戏中运用实时光照、超高分辨率纹理以及海量 Sprite 成为现实。<br><br>欢迎获取 Unity 最详尽全面的 2D 进阶开发指南，专为志在打造商业级 2D 游戏的美术师与开发者倾力编写。<br><br>[下载电子书（Download the e-book）](https://resources.unity.com/games/2d-game-art-animation-lighting-for-artists-ebook?ungated=true%3Futm_source&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) |
| :---: | :--- |

> [!TIP]
> **关于摄像机视距的建议**
> 
> 无论在 2D 还是 3D 游戏中，都需要权衡 UI 应当在屏幕空间保持恒定物理尺寸，还是随特定游戏物件在世界空间中产生近大远小的透视变化。当 UI 置于 3D 世界空间（例如角色头顶的状态条）时，必须合理设置摄像机拉近时的最大尺寸上限，以及远离时的视锥剔除距离（Cull Distance）。

## 从常用 DCC 工具中高效导出图形

为了呈现符合自己构想的美丽画面，你付出了大量心血，自然希望能够尽可能快速地将它们全部导入 Unity 中。

为了避免逐个图层繁琐另存为单张 PNG 文件的冗长低效流程，请遵循以下实用建议来高效导出你的 Sprite。

### 从 Adobe Photoshop 导出

Photoshop 支持将图层导出并保存为独立文件，格式涵盖 PSD、BMP、JPEG、PDF、Targa 和 TIFF 等。图层在保存时会自动命名，你还可以设置特定选项来控制名称的生成规则。

按照以下步骤可便捷地将数量有限的图层批量导出为文件：

1. 从菜单栏中选择 **File > Export > Export Layers To Files（文件 > 导出 > 将图层导出到文件）**。

![](media/image37.jpeg)
_在 Adobe Photoshop 中准备批量导出图层_

2. 在“将图层导出到文件”对话框中，点击 **Browse（浏览）** 指定导出文件的目标存放目录。默认情况下，生成的文件将保存在源文件所在的同级示例文件夹中。

![](media/image38.jpeg)
_自动化图层导出配置界面_

3. 如果希望导出的 Sprite 具有统一的文件名前缀，可在文本框中输入前缀（例如 `tile_wood01.png`、`tile_bricks01.png` 等）。
4. 勾选 **Visible Layers Only（仅限可见图层）**，以便仅导出在图层面板中处于可见状态的图层。
5. 选择 **PNG-24** 作为 **File Type（文件类型）**（取消勾选在此处毫无必要的 **ICC Profile** 选项）。
6. 进入 **PNG Options**，勾选 **Transparency（透明度）** 与 **Trim Layers（裁切图层）**（保持取消勾选 **Interlaced**）。
7. 点击 **Run（运行）**，稍作等待后，Sprite 便会自动导出至指定文件夹。

请牢记，所有图层都会被单独分开导出。此方法不会将图层组考虑在内。如果你有一个由多个图层组合构成的物件，请在导出前先将其合并。

现在，让我们了解如何从 Photoshop 中[导出包含多个图层的 Sprite](https://helpx.adobe.com/photoshop/using/generate-assets-layers.html)。这种方法需要更繁琐的前期设置，但它为导出的图像提供了更强大的掌控力。

首先，你需要明确图层或图层组的命名规则，这是你想要生成 Sprite 的源头。从菜单中选择 **File > Generate > Image Assets（文件 > 生成 > 图像资源）**。

Photoshop 会在源 PSD 所在目录下自动生成文件夹，并将标记导出的所有图层或图层组另存为 PNG 文件输出。如果你尚未保存 PSD 文件，它会在桌面上创建文件夹。只要你后续对任何标记导出的图层或文件夹进行修改，图像资产都会在后台（全自动）重新导出。

在图层名称前添加文件夹名称和一个正斜杠，即可为对应的 Sprite 指定归属文件夹。若要将以下三个木桶 Sprite 归组到同一个文件夹中，只需在图层名称前添加“`barrel/`”即可。

![](media/image39.jpeg)
_通过图层命名在 Photoshop 中自动化导出多图层精灵：三个不同状态的木桶精灵被自动归档至同名子文件夹下_

若要修改 Sprite 的尺寸，可在图层名称前添加指定的尺寸数值或百分比缩放比例。例如，将图层命名为“`50% barrel/barrel.png`”或“`80 x 160 barrel/barrel.png`”。在指定尺寸时，Photoshop 会默认以像素作为基本单位。

### 从 Adobe Illustrator 导出

从矢量工具 Adobe Illustrator 导出素材时，请遵循针对 Photoshop 文件的标准操作指引：

1. 将 Adobe Illustrator 文件导出为 **PSD**。
2. 在 Photoshop 中打开该 PSD 文件，随后要么遵循上述针对 Photoshop 的操作说明，要么参见下文的 [PSD Importer 小节](#基于-psd-importer-的极速工作流)。

你也可以直接从 Illustrator 导出为 PNG 等格式，但在正式引入游戏工程前，务必先在 Photoshop 等图像处理软件中确认光栅化图像的边缘与透明度呈现无误。

![](media/image40.jpeg)
_亦可直接从 Illustrator 导出 PNG 等光栅格式，但在正式引入引擎前，务必先在图像软件中确认光栅化边缘与透明度表现正常_

### 从 Affinity Photo 或 Affinity Designer 导出

Serif 出品的 Affinity Photo（位图）与 Affinity Designer（矢量）均提供了一个名为 [Export Persona](https://www.creativebloq.com/how-to/affinity-designer-how-to-use-the-export-persona) 的专属导出模式。使用方法如下：

1. 点击应用程序工具栏左上角的专属图标切换至 **Export Persona** 工作区。

![](media/image41.jpeg)
_Affinity Photo 中的 Export Persona 工作区_

2. 从图层或图层组创建切片（Slice）以导出 Sprite。切换至右侧的 **Layers（图层）** 标签页，选中要导出的图层，然后点击 **Create Slice（创建切片）** 按钮。
3. 切换至 **Slices（切片）** 标签页，勾选要导出的切片。确认所有切片的导出预设（Export preset）均已设为 **Single PNG**。

![](media/image42.jpeg)
_在 Affinity Photo 中将导出预设设置为 Single PNG_

4. 点击 **Export Slice（导出切片）**，并在弹出提示时选择目标文件夹。直接将 Sprite 导出到 Unity 项目的 `Assets/` 文件夹中可以显著节省时间。
5. 选择目标文件夹后，**Continuous（持续导出）** 选项即变为可用状态。启用该选项后，每当你修改图层时，切片都会自动重新同步导出。
6. 为更精细地控制导出的 Sprite，可点击切片名称左侧的箭头图标，手动配置详细的导出选项。

![](media/image43.jpeg)
_在 Affinity 中为 Sprite 切片精细配置导出选项_

7. 在 **Path（路径）** 区域为你的 Sprite 指定子文件夹。在示例中，所有木桶相关的 Sprite 均存放在“`barrel`”子文件夹中。文件格式设为 PNG，分辨率缩放比例设为 1x。这意味着不进行缩放，Sprite 将按其 100% 的原始尺寸导出。你还可以点击“**+**”按钮一次性输出多种尺寸。
8. 对于多平台游戏，可为 Sprite 选择额外的尺寸以便针对其他设备构建项目。例如，选择 2x 缩放可生成适用于高分屏的“Retina”Sprite。展开窗口底部的另一个“**+**”按钮还允许添加额外的文件格式（例如在导出 PNG Sprite 的同时并行输出 JPG 文件）。

![](media/image44.jpeg)
_Affinity 中的导出选项（Export Options）窗口_

### 从 Krita 导出

Krita 是一款免费开源的光栅图像编辑器，主要专为数字绘画与 2D 动画而设计。

![](media/image45.jpeg)
_在 Krita 中使用图层导出脚本_

若要从 Krita 中导出素材，请先保存你的文档，随后完成以下步骤：

1. 进入 **Tools > Scripts > Export Layers（工具 > 脚本 > 导出图层）**。在弹出窗口中选择输出的初始目录（Initial directory），导出的 Sprite 文件最终会生成在该目录下。
2. 在“导出图层”选项中，勾选名为 **Adjust export size option to layer content（根据图层内容调整导出尺寸）** 的选项。这会将图层裁切为其理想尺寸，不留任何多余的透明留白像素作为填充。此处提供了两个可选项：
   - **Group as layer（将图层组视为单一图层）**：该选项将导出图层组而非各个单独的图层，对于由多个图层构成的 Sprite 尤为实用。不过导出器只会识别层级树中最顶层的图层组，因此你的 Sprite 不能嵌套在其他图层组内。
   - **Ignore invisible layers（忽略不可见图层）**：当你想在导出时排除某些 Sprite 时，此设置非常方便，只需直接关闭它们的图层可见性即可。
3. 选择 PNG 作为 **Image extensions（图像扩展名）**。点击 **OK**，Sprite 便会自动导出至你选定的文件夹中。

> [!TIP]
> **关于调色板的建议（Color palettes）**
> 
> 如果你已经为整个游戏 UI 确立了一套标准配色方案，建议在 Unity 中创建一个具有相同颜色的[色板库（Swatch Library）](https://docs.unity3d.com/2019.3/Documentation/Manual/PresetLibraries.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。
> 
> 在任意颜色选择器面板窗口中，点击右上角竖向省略号菜单中的 **Create New Library（创建新库）**。然后选择 **Project Folder** 作为其存放位置（Location）。这会在 `Editor` 文件夹下生成一个 **Swatch Library ScriptableObject** 资源文件。任何使用该工程的团队成员现在都可以无缝访问这套共享的颜色集合。
> 
> 在搭建 UI 时，团队成员可以十分便捷地从该色板库中直接调用标准色彩，确保配色严谨一致。

## Sprite Editor 与核心设置

当你导入 UI 图像时，最常见的做法是在 **Texture Type（纹理类型）** 设置中选择 **Sprite (2D and UI)**，将其作为 2D Sprite 引入。

若要将该纹理类型设为项目的默认导入行为，可进入 **Project Settings**，随后依次选择 **Editor > Default Behavior Mode** 并将其设为 **2D**。如果设置为 3D 项目，新图像会被默认作为通用 Texture（纹理）导入。这些普通纹理依然可以在 UI 系统中使用，但会面临某些功能限制。

![](media/image46.jpeg)
_当纹理类型设为 Sprite (2D and UI) 时，Unity 会采取专门的优化处理：在 Unity UI 中，Sprite 资产兼容高级的 **Image** 组件，而普通 Texture 仅兼容简易的 **Raw Image** 组件_

> [!TIP]
> **关于资产类型的建议（Asset types）**
> 
> 你可以在 **Project** 视图中同时选中多个相同类型的资产，一次性批量修改它们的导入类型。如果不慎选中了多种不同类型的资产，Inspector 中会弹出 **Narrow the Selection（缩小选择范围）** 菜单。此时只需从中单独挑选出你希望批量修改的同类型纹理资产即可。

### 核心 Sprite 属性与设置

将图像作为 Sprite 导入后，你将解锁更多可用选项，包括强大的 [Sprite Editor（精灵编辑器）](https://docs.unity3d.com/Manual/SpriteEditor.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。如果尚未安装，请从 **Package Manager** 中安装 **2D Sprite 功能包**。

以下是 Inspector 中的几项核心设置：

- **Sprite Mode（精灵模式）**：
  - **Single（单精灵）**：图像本身包含一个用于游戏中的独立元素。打开 Sprite Editor 可为你提供将其制作成平铺或九宫格（9-slice）拉伸的选项，还可以使用 Sprite Editor 精确调整其轴心点（Pivot）。

![](media/image47.jpeg)
_在 Sprite Editor 中对按钮背景进行九宫格切图（9-slicing）：图像被四条边框划分为 9 个区域，在后续界面拉伸缩放时，四个圆角保持原生比例不变形，仅中间区域发生拉伸_

  - **Multiple（多精灵/精灵表）**：图像可在 Sprite Editor 中被切割为多个 Sprite 切片，并像 Single 模式那样为每个切片单独赋予边框和自定义轴心点。这通常用于序列帧动画或同一按钮的不同交互状态。

![](media/image48.jpeg)
_在 Multiple 模式下使用 Sprite Editor 自动化切图，切割出的独立子精灵将整齐展示在 Project 资产视图中_

  - **Polygon（多边形网格）**：此选项将 Sprite 裁剪为多边形形状。你可以在 Sprite Editor 的 Outline 分组中微调几何控制点。

![](media/image49.jpeg)
_使用 Polygon 模式并调整 Outline 图层以紧密裁剪透明像素_

- **Packing Tag（打包标签）**：这是源自已被弃用的 Sprite Packer 的遗留功能，目前已被 Sprite Atlas 全面取代。
- **Pixels Per Unit (PPU)**：用于指定 Sprite 的像素密度（参见前文的 [Unity 中的 Sprite 分辨率规范小节](#unity-中的-sprite-分辨率规范)）。
- **Mesh Type（网格类型）**：
  - **Tight（紧密网格，默认推荐）**：通过自动调整精灵网格轮廓来紧密贴合非透明像素、剔除透明留白区域，从而大幅降低过度绘制（Overdraw），显著提升 2D 与 UI 的渲染性能。若需要对网格轮廓拥有更高的个性化掌控度，可在 Sprite Editor 中通过 **Outline** 选项手动修改多边形控制点（关于减少重叠像素与过度绘制的更多细节，可阅读[官方技术博客](https://blog.unity.com/technology/a-lightning-round-of-great-tips-for-2d-games?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)）。

![](media/image50.jpeg)
_在 Sprite Editor 中精细调整系统自动生成的 Sprite 紧密网格轮廓（Outline）_

  - **Full Rect（全矩形网格）**：Sprite 将使用与指定 Sprite 尺寸完全相等的矩形网格。生成的 Sprite 网格更为简单、顶点更少，但代价是带来了透明像素的过度绘制开销。在大多数情况下，通常更推荐保留默认的 Tight 选项。

> [!TIP]
> **关于资产导入配置的建议（Asset setup）**
> 
> 借助 [AssetPostprocessor](https://docs.unity3d.com/2022.1/Documentation/ScriptReference/AssetPostprocessor.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 自动化将每个新加入的资产配置为 Sprite (2D and UI) 的过程。
> 
> 你可以编写脚本以确保添加到特定目录下的所有资产都能自动应用正确的导入设置。查阅[官方文档](https://docs.unity3d.com/Packages/com.unity.2d.sprite@1.0/manual/DataProvider.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)了解为 Sprite 设置此类 AssetPostprocessor 的代码示例。

- **Extrude Edges（外延边缘）**：导入 Sprite 时，默认的 Tight 网格类型会裁剪透明像素。Extrude Edges 允许你向外扩展生成的几何轮廓，以避免纹理采样时的像素边缘杂色渗透（Pixel bleeding）或其他潜在瑕疵。
- **Pivot（轴心点）**：这是 Sprite 的中心锚点。当你在 Inspector 中修改 GameObject 的位置、缩放或旋转时，变换均围绕该轴心点展开。除了相对于 Sprite 的 Full Rect 的一系列预设位置外，还可以借助 Sprite Editor 以像素级精度进一步微调轴心点。

![](media/image51.jpeg)
_在 Sprite Editor 中精确微调剑形精灵的轴心点（Pivot）_

- **Generate Physics Shape（生成物理形状）**：允许 GameObject 通过 **Polygon Collider 2D** 组件直接复用 Sprite 的几何轮廓形状用于 2D 物理判定。

### Sprite Renderer 与 Canvas Renderer 的选型差异

为了将 2D Sprite 作为游戏世界的一部分渲染在 3D 场景中，GameObject 可以使用 [Sprite Renderer](https://docs.unity3d.com/ScriptReference/SpriteRenderer.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 组件。该组件利用来自 Sprite 导入设置的信息来正确显示 Sprite。

> [!TIP]
> **关于 Visual Elements 的提示**
> 
> UI Toolkit 目前暂不支持 World Space（3D 世界空间）渲染。虽然你无法直接将视觉元素（Visual Elements，UI Toolkit 的核心构建块）附加到 GameObject 上，但你可以借助 [RuntimePanelUtils](https://docs.unity3d.com/Packages/com.unity.ui@1.0/api/UnityEngine.UIElements.RuntimePanelUtils.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 工具类，将 UI 元素与世界坐标（World）、屏幕坐标（Screen）以及面板坐标（Panel）精确匹配对齐。这能帮助你在角色头顶上展示诸如浮动血条（Floating Health Meter）等界面元素。

例如，若将 **Draw Mode** 设置为 **9-slice**，组件将使用在 Sprite Editor 中配置的边框参数来正确渲染图像。它还会使用 Sprite 导入设置中的 **Pixels Per Unit** 信息。查阅[官方文档](https://docs.unity3d.com/2021.2/Documentation/Manual/Sprites.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)了解有关 Sprite Renderer 的更多详细信息。

如果 Sprite 使用 Unity UI 系统呈现在世界空间（World Space）中，挂载该 Sprite 的 GameObject 将置于一个 [Canvas](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/UICanvas.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 之内。此时 Sprite 将通过 [Image](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/UIVisualComponents.html#image?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 组件进行渲染，而 **Image** 组件同样会读取 Sprite 的配置信息来正确显示图像。更多细节请参阅 [Unity UI 章节](#unity-ui-ugui)。

## 基于 PSD Importer 的极速工作流

将图层导出为 PNG 文件格式是处理 Sprite 最常见的工作流，但你也可以将 PSD 文件直接导入 Unity 中。默认情况下，这会将 PSD 的各个图层合并压平为单张图像，这通常并非我们想要的效果。

借助 [PSD Importer](https://docs.unity3d.com/Packages/com.unity.2d.psdimporter@8.0/manual/index.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)，我们可以将各个图层保留为独立的单个 Sprite。当你在 Photoshop 中编辑和绘制图层时，修改会即时在 Unity 编辑器中生效可见。将 PSD 源文件直接存放在 Unity 工程中，也让将其纳入版本控制体系变得更加轻松方便。

你需要将 Photoshop 文件保存为 Photoshop 大型文档格式（即 `.psb` 文件）。如果你使用的是 Unity 2019 LTS 或更高版本，可以在工程的任意位置引入[这两份脚本](https://docs.unity3d.com/Packages/com.unity.2d.psdimporter@8.0/manual/PSD-override.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)，以直接启用对 `.psd` 文件扩展名的兼容支持。

![](media/image52.jpeg)
_在 Unity 2019 LTS 及更高版本中，PSD Importer 可通过添加两份脚本同时支持 PSD 文件与 PSB 文件_

![](media/image53.jpeg)
_在 Photoshop 中制作 UI 资产：通常每个元素都拥有专属的图层组（Group）或者是智能对象（Smart Object）。智能对象允许你孤立聚焦于单个元素进行创作，并能完整保留其原始高分辨率，即使后续在主文档中调整尺寸也不会失真_

在下方示例中：

- 新导入的 PSD 文件在 Project 视图中默认以扁平化纹理呈现。
- 切换至 PSD Importer 会将每个图层显示为独立的 Sprite。
- Inspector 中将解锁更多高级配置选项。

如此一来，每个图层均作为独立的 Sprite 运作，随时可集成到你的 UI 之中。

![](media/image54.jpeg)
_切换至 PSD Importer 后，Inspector 将展示更多选项_

在处理 UI 资产时，请在 Inspector 的 **Character Rig** 下取消勾选 **Use as Rig** 选项。该设置仅对 2D 角色骨骼动画生效。你还可以在此找到导入图层的各项细分选项（例如丢弃隐藏图层、按图层将对象分组等）。

Project 视图中来自 PSD 的 Sprite 可以像常规 Sprite 一样使用。关于如何使用该功能包的更多细节，请阅读 [2D 动画指南](https://resources.unity.com/games/2d-game-art-animation-lighting-for-artists-ebook?ungated=true)或[官方技术博客](https://blog.unity.com/technology/how-to-speed-up-2d-art-workflows-with-2d-psd-importer?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。

![](media/image55.jpeg)
_如果在 Sprite Editor 中打开 PSD，可以配置轴心点（Pivot）、边框（Border）以及图像矩形区域（Image Rect）_

## Sprite Atlas

Unity 的 Sprite Atlas 功能将你的所有 UI 资产打包到单张纹理中。它为这些纹理的生成提供了额外的控制，并消除了在 DCC 应用程序中手动打包图集的需要，从而为你节省宝贵的时间——特别是当你需要修改并重新排列图集中的元素时。

若要创建新的 Sprite Atlas，在 **Project** 窗口中右键点击（或选择顶部工具栏中的 **Assets** 菜单），然后选择 [Create > 2D > Sprite Atlas](https://docs.unity3d.com/Manual/class-SpriteAtlas.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。

为图集赋予一个具有描述性的名称。然后在 **Objects for Packing** 选项中，选择你想要包含的 Sprite，或者直接包含整个文件夹。**Include in Build** 选项应当默认处于勾选状态。

充分利用 Sprite Atlas 的两大核心优势：

- **将多个 Sprite 打包到单张纹理中以减少 Draw Call**：每个带有不同材质或纹理的网格都需要在屏幕上单独绘制，这会增加渲染耗时并可能降低游戏的帧率。使用 Sprite Atlas 将多张纹理合并为单张综合纹理。随后 Unity 就可以调用这张单张纹理来发起一次 Draw Call。被打包的纹理可以一次性全部访问，从而带来更低的性能开销。
- **根据设备类型缩减 Sprite 尺寸**：在 Unity 中，对整个 Sprite Atlas 进行缩放比缩放单个 Sprite 更高效，并能将缩放后的图集分配给不同的设备。参见下文的变体图集（Variant Sprite Atlas）。

![](media/image56.jpeg)
_Unity 中的 Sprite Atlas_

### Variant Sprite Atlas

使用 [Variant Sprite Atlas](https://docs.unity3d.com/Manual/MasterVariantAtlases.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 为特定设备按比例缩小 Sprite。这会生成 Atlas Texture 的低分辨率副本，并支持具有不同硬件限制的多种平台。

Variant Sprite Atlas 本身不包含 Sprite，而是依赖于 Inspector 中 **Master Atlas** 字段所设置的母图集（Master Sprite Atlas）。创建母图集后，将其 **Type** 更改为 **Variant**，并在 0.1 到 1 的范围内选择一个 **Scale** 缩放比例。

![](media/image57.jpeg)
_配置 Variant Sprite Atlas_

请注意，当同一个 Sprite 出现在两个都启用了 Include in Build 的 Sprite Atlas 中时，可能会引发潜在的冲突。Unity 必须从这两个图集中随机选择一张纹理（详见[解决不同 Sprite Atlas 场景冲突](https://docs.unity3d.com/Manual/SpriteAtlasScenarios.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)了解更多信息）。

为避免此类冲突，请仅为 **Variant Atlas** 启用 **Include in Build**，并对 **Master Atlas** 禁用该选项。这样一来，Unity 在运行时便只会加载低分辨率版本的 Sprite。

---

# Unity UI (uGUI)

![](media/image58.jpeg)
_Unity [UI Samples](https://assetstore.unity.com/packages/essentials/ui-samples-25468#description?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 官方示例资产中展示的基于 GameObject 的经典 UI 元素_

[Unity UI](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/index.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 是一套基于 `GameObject` 的经典界面系统。如果你此前曾在 Unity 中开发过游戏或交互应用程序，想必已经对其相当熟悉。

在 Unity UI 中，界面的每一个组成部分都通过挂载于场景中的组件，结合 Game 视图进行可视化排版、布局与样式定义。所有 UI 部件在 Scene 视图的 Hierarchy（层级视图）中均表现为清晰的 GameObject 节点。

## 使用 Unity UI 进行设计

由于构成界面的每一个部件本质上都是普通的 GameObject，因此它们与 Unity 引擎内的其他工具和系统（如动画系统、物理系统）具备天然的互通性。需要明确的是，在 Unity UI 体系下，所有 UI 相关的 GameObject 都必须作为子节点存在于包含 [Canvas](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/UICanvas.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 组件的对象之下。

![](media/image59.jpeg)
_在 Canvas（画布）节点下创建全新的 UI 类型 GameObject_

### 核心积木：Canvas（画布）

Canvas 在 Scene 视图中呈现为一个矩形线框区域。挂载在 Canvas 下的 UI 元素严格按照它们在 Hierarchy 层级树中的先后顺序进行绘制与遮挡渲染：排在顶部的子节点最先渲染，排在下方的子节点随后渲染并覆盖在前者之上。只需在 Hierarchy 中上下拖拽调整节点顺序，即可实时改变层叠关系。

Canvas 支持三种截然不同的渲染模式（Render Mode）：

1. **Screen Space – Overlay（屏幕空间 - 覆盖）**：该模式将整套 UI 渲染在整个 3D 场景的最顶层。无论 3D 物体在空间中如何摆放，都绝不会遮挡该 UI。Canvas 的物理尺寸始终自动与 Game 视图分辨率保持 1:1 精确匹配，不受场景后处理（Post-processing）效果影响。
2. **Screen Space – Camera（屏幕空间 - 摄像机）**：与 Overlay 模式类似，但 Canvas 会被置于指定摄像机（Camera）前方某一特定的平面距离（Plane Distance）处。摄像机的视场角（FOV）、透视投影方式等参数会直接影响 UI 的透视表现。3D 场景中的物体可根据其真实空间距离穿插在 Canvas 之前或之后。
3. **World Space（世界空间）**：在此模式下，Canvas 彻底退化为一个存在于 3D 空间中的普通 GameObject。其尺寸通过自身的 **RectTransform** 手动定义。UI 元素将完全根据其在场景中的 3D 坐标，与周围的 3D 模型产生真实的前后物理遮挡。这是制作游戏内 3D 头顶血条、科幻全息面板或环境交互界面的首选模式。

![](media/image60.jpeg)
_三种 UI 渲染模式对比（从左至右）：用于全屏顶层覆盖的 Screen Space – Overlay、用于结合特定摄像机视效的 Screen Space – Camera，以及将界面无缝嵌入游戏世界物理空间的 World Space_

初次新建 Canvas 时，渲染模式默认采用 Screen Space – Overlay。由于此时 1 个 Unity 单位（在 3D 空间通常代表 1 米）对应屏幕上的 1 个像素，因此在 1080p（1920×1080）分辨率下，该 Canvas 在 Scene 视图中将显示为高达 1920×1080 米的超大矩形，在视觉上远大于场景中的普通 3D 模型。

> [!TIP]
> **提示：分辨率（Tip: Resolution）**
> 
> 在 Unity 中根据视觉原型（Mockup Screens）搭建 UI 元素时，请将 Game 视图的分辨率匹配至绘图软件中所使用的参考分辨率（Reference Resolution）。同时，请确保 [Image 控件（Image control）](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-Image.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 通过点击 **Set Native Size（设为原始尺寸）** 以 1:1 的点对点像素比例精确显示。

如果因场景中物件尺寸差异悬殊而在编辑时迷失焦点，请善用聚焦快捷键：在 Hierarchy 中双击目标对象，或在任意视图中选中对象并按下 **F** 键，视口即可瞬间居中聚焦至该选定物体。

![](media/image61.jpeg)
_默认采用 Screen Space – Overlay 模式的 UI Canvas 在 Scene 视图中显得极其庞大。请参考左下角极小的场景 3D 模型作为尺寸对照_

> [!TIP]
> **提示：效果预演（Tip: Previsualization）**
> 
> 善用 **Game 视图**与 [Device Simulator（设备模拟器）](https://docs.unity3d.com/Manual/device-simulator-view.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 窗口，快速预演并查看 UI 在不同目标屏幕上的实际呈现效果。
> 
> ![](media/image62.jpeg)
> _使用 Device Simulator 模拟真实移动设备的异形屏与安全区排版_
> 
> [Device Simulator（设备模拟器）](https://docs.unity3d.com/Manual/device-simulator-view.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 内置了多种预设的移动设备，但你也可以在 Game 视图中添加自定义的目标屏幕。

## 布局与预置 UI 控件

Canvas 下的所有 UI 元素均使用专属的 [RectTransform](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/class-RectTransform.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 组件替代了常规的 **Transform** 组件。**RectTransform** 本质上是一个具备二维边界尺寸的矩形变换容器。

**RectTransform** 引入了名为 [Anchors（锚点）](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/UIBasicLayout.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 的核心布局概念。在 Scene 视图中，锚点表现为四个可自由拖拽的小三角形手柄，在 Inspector 中亦提供了丰富的数值输入与对齐预设。

![](media/image63.jpeg)
_Inspector 中的 **RectTransform** 锚点预设面板（Anchor Presets）：按钮元素将依据其重构的锚点坐标进行联动排版。默认情况下，轴心点（Pivot）位于物体几何中心（X: 0.5, Y: 0.5）_

如果一个 **RectTransform** 的父级同样是一个 **RectTransform**，你可以通过多种方式将子级锚定在父级容器中：将其锚定至父级的边缘、中心，或是随着父级尺寸的变化发生拉伸（Stretch）。

![](media/image64.jpeg)
_当前选中的 **RectTransform** 被锚定在其父级的底部中心位置，底部间距（Bottom）为 161 像素，水平中心偏移（PosX）为 0 像素_

Unity 预置了丰富的标准开箱即用 UI 控件：
- **A) 预制 UI 对象**：包括 **Text (TMP)**、**Button**、[Slider（滑动条）](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-Slider.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)、**Toggle（单选/复选框）**、**Dropdown（下拉列表）**、**InputField（输入框）**、**Scrollbar（滚动条）**、**Panel（面板）** 以及 **Scroll View（滚动视图）**。复合控件通常由多个带有语义命名的子节点拼接而成，各子节点挂载有对应的 **Image** 组件用于呈现视觉外观。
- **B) RectTransform 辅助控件**：辅助手柄与锚点预设能够帮助你精准对齐元素、将其牢牢固定在 Canvas 的参考边界上，或随屏幕分辨率平滑拉伸缩放。
- **C) 自动化组件装配**：创建预置元素时，Unity 会自动补全所需的必要组件。例如创建 **Button** 时，会自动挂载 **Image** 基础组件、包含文本标签的子 GameObject，以及核心的 **Button** 交互组件。
- **D) Unity Events 事件系统**：交互组件均自带事件触发回调。触发的动作可以是某个脚本方法，也可以是直接操控某个 GameObject 的激活或隐藏。例如，**Button** 内置了 `OnClick` 事件，**Slider** 内置了 `OnValueChanged` 事件，均可零代码驱动基础逻辑。

![](media/image65.jpeg)
_在 Scene 视图中操控 UI 对象时，请选用专用的 Rect Tool（快捷键 T）替代常规的移动旋转控制柄_

> [!TIP]
> **关于 Canvas 性能优化的核心准则**
> 
> 如果将数千个 UI 元素一股脑塞进单一的顶级 Canvas 中，那么哪怕其中只有一个微小的动态文字发生了数值跳动，都会强制整个 Canvas 对所有网格进行全量重新计算与批处理重建（Dirty Canvas Rebuild），从而带来剧烈的 CPU 性能颠簸（关于 Canvas 深度调优可参考[官方优化清单指南](https://unity.com/how-to/unity-ui-optimization-tips?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)）。
> 
> **最佳实践**：充分利用 Unity UI 支持多级 Canvas 的特性，按照元素的刷新频率对界面进行分层隔离。将静止不变的静态背景底板放置在独立的父级 Canvas 中，而将频繁跳动刷新的数值、血条放置在更小粒度的子级 Canvas（Sub-canvas）中。

## 自动布局系统

当需要对界面元素进行自动排列、等距间距计算或自适应容器伸缩时，可借助 [Add Component > Layout](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/UIAutoLayout.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 菜单下的自动布局组件系列。常见的布局组件包括：
- `Horizontal Layout Group`：将子节点自动沿水平方向等距横向排布。
- `Vertical Layout Group`：将子节点自动沿垂直方向纵向排布。
- `Grid Layout Group`：将子节点格式化为均匀的网格阵列。
- `Content Size Fitter`：使父容器矩形自动根据内部子元素的内容总量自适应调整自身宽高。

有关如何使用这些组件的更多说明，请参阅[官方文档](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/UIAutoLayout.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。

> [!NOTE]
> 自动布局组件在运行时会产生额外的递归布局计算开销。出于性能考量，请勿在高频滚动的密集列表等重度性能场景中无节制嵌套使用。

## Canvas Scaler（画布缩放器）

每个根 Canvas 节点上都挂载着一个关键的 [Canvas Scaler](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-CanvasScaler.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 组件。它负责统领整套界面的像素密度映射，并主导不同屏幕分辨率与宽高比下的界面缩放法则。

在 **World Space（世界空间）**渲染模式下，UI Scale Mode（UI 缩放模式）会被设为 **World**。在 **Screen Space（屏幕空间）**渲染模式下，UI Scale Mode 则提供三种选项：**Constant Pixel Size（恒定像素大小）**、**Constant Physical Size（恒定物理大小）**以及 **Scale with Screen Size（随屏幕尺寸缩放）**。**Canvas Scaler** 的配置选项会随所选模式的不同而相应变化。

![](media/image66.jpeg)
_根据不同的发布目标，在 **Canvas Scaler** 中选取匹配的缩放模式_

### Constant Pixel Size（恒定像素大小）

在该模式下，无论屏幕尺寸如何变化，UI 元素始终保持固定的像素大小。其设置项包括：
- **Scale Factor（缩放倍率）**：Canvas 内的所有 UI 元素均按此系数进行整体缩放。
- **Reference Pixels Per Unit（每单位参考像素数）**：指定精灵在此 Canvas 中的预期像素密度。默认值为 100 PPU，但应与你的 Sprite 精灵实际 PPU 保持一致。

假设你的设计原型采用 1920×1080 像素的分辨率。若游戏摄像机的正交大小（Orthographic Size，即中心到边缘的距离）设为 5，则 Game 视图在世界空间中的总高度为 10 个单位。面对高度为 1080 像素的目标屏幕，若要实现点对点（Pixel Perfect）的精准显示，Sprite 精灵的 PPU 设置应为 108（即 $1080 / 10 = 108$）。

![](media/image67.jpeg)
_调节 Reference Pixels Per Unit 设置能增减 **Image** 组件中图形的像素显示密度（如下方右侧按钮所示）。对于按钮图形，采用九宫格切图（9-slice）可在拉伸不同尺寸的同时保持四个圆角清晰锐利_

### Constant Physical Size（恒定物理大小）

该模式可确保无论屏幕尺寸与物理分辨率如何变化，UI 元素始终保持恒定的物理现实尺寸。其设置项包括：
- **Physical Unit（物理单位）**：用于同时定义位置与尺寸的物理计量单位（如厘米、毫米或点 Points 等）。
- **Fallback Screen DPI（回退屏幕 DPI）**：当系统无法获取目标设备的真实屏幕 DPI 时所采用的回退参考值。它代表屏幕每平方英寸包含的物理像素数。通常 300 以上的数值被视为高分辨率（Retina 级别）。
- **Default Sprite DPI（默认精灵 DPI）**：为 PPU 数值与 Reference Pixels Per Unit 相匹配的精灵定义每英寸像素数（DPI）。
- **Reference Pixels Per Unit（每单位参考像素数）**：若精灵具备此 Pixels Per Unit 设置，其 DPI 将与 Default Sprite DPI 设置保持一致。

![](media/image68.jpeg)
_可查阅[该官方文档页面](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/HOWTO-UIMultiResolution.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)获取关于多分辨率自适应设计的实用技巧_

### Scale with Screen Size（随屏幕尺寸缩放，移动端首选推荐）

此模式会根据给定的参考分辨率（Reference Resolution）自动计算，使得 UI 元素在更大尺寸的屏幕上等比放大、在更小屏幕上等比缩小。其设置项包括：
- **Reference Resolution（参考分辨率）**：UI 布局初始设计所针对的基准分辨率。若实际屏幕分辨率大于此值，UI 会等比放大；若小于此值，UI 会等比缩小。
- **Screen Match Mode（屏幕匹配模式）**：决定缩放计算是以屏幕宽度为基准、以高度为基准，还是在两者之间按权重混合。
- **Match（宽高偏好滑动条）**：当使用 Screen Match Mode 时，通过此滑动条决定更倾向于遵循哪一个轴向。当输出分辨率的宽高比与参考分辨率不一致时，该滑块尤为实用。
- **Reference Pixels Per Unit（每单位参考像素数）**：指定精灵的预期像素密度。默认值为 100 PPU，但应与你的美术切图规格保持一致。

下方示例展示了将参考分辨率（Full HD 1920×1080 像素）适配到 3440×1440 像素的带鱼屏 Game 视图分辨率的情形：上方画面使用宽度（Width）来匹配不同分辨率，下方画面则使用高度（Height）进行匹配。在实际项目中，最佳契合点通常是介于两者之间的折中值。

![](media/image69.jpeg)
_在 Game 视图中测试 UI 在其他屏幕尺寸下的外观表现。在此示例中，Match 设置将 HD 屏幕针对 3440×1440 像素的输出分辨率进行了适配调整_

## 借助 Image 组件定制视觉呈现

除了 **RectTransform** 提供的布局外围，UI GameObject 的核心视觉质感主要由 **Image** 组件赋予。

![](media/image70.jpeg)
_剖析一个标准的 UI Button (TextMesh Pro) 复合对象的组件构成_

以创建一个经典的 UI **Button** 为例：名为 Button 的根节点上挂载了 **Image** 组件以提供矩形底框背景，其子节点挂载了 **TextMesh Pro - Text (UI)** 组件以显示按钮文本。

如果添加一个 [Slider（滑动条）](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-Slider.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)，Unity 会在 Hierarchy 层级树中自动创建多个对象，分别代表滑动条的背景（Background）、填充区域（Fill Area）以及滑块手柄（Handle）。你可以通过调整这些 GameObject 的参数来定制 UI 对象的外观风格。

定制 UI 对象的外观主要在于调整其各个组件的设置。让我们首先来了解 **Image** 组件的设置选项。

![](media/image71.png)
_**Image** 核心组件参数一览_

**Image** 组件的核心属性包括：
- **Source Image**：拖入目标 Sprite 精灵纹理。
- **Color**：全局色彩叠加染色（Tint）。善用此项可以在同一张灰色按钮底图上，通过染色直接派生出绿色确认按钮与红色取消按钮，节省贴图空间。
- **Material**：切换为自定义 UI 材质球。若为材质指定带有光照响应的 Shader（如 [`UI/Lit`](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@14.0/manual/2DShader-SpriteLit.html) 或 [`URP/2D/Sprite-Lit-Default`](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@14.0/manual/2DShader-SpriteLit.html)），UI 甚至能够实时接收场景光源的影响。
- **Raycast Target**：定义该元素是否接收点击或触摸射线判定。对于绝大多数纯装饰性的背景图和静态图标，**强烈建议关闭 Raycast Target**，以大幅降低运行时的射线碰撞检测开销。
- **Image Type（图像类型）**：
  - **Simple（简易）**：整张 Sprite 整体缩放。勾选 **Preserve Aspect** 可保持长宽比不变形。
  - **Sliced（切片/九宫格，高频推荐）**：应用在 Sprite Editor 中配置好的九宫格边框。界面缩放拉伸时，仅拉伸中央区域，四个边角始终保持原生比例无畸变。
  - **Tiled（平铺）**：与 Sliced 类似，但中央拉伸区域改为以平铺图案方式无缝平铺填充。
  - **Filled（填充）**：沿指定轴向、以指定起点和填充比例（Fill Amount）对图像进行截断显示，常用于制作技能冷却转圈（CD 遮罩）、环形进度条或血条。

![](media/image72.jpeg)
_被错误拉伸变形的图标（左），点击 Set Native Size 按钮后瞬间恢复原生比例与尺寸（右）_

对于仅需显示原始纹理或 Render Texture（渲染纹理，如 3D 角色实时模型投影、后处理画面实时回传）的特殊场景，Unity 还提供了轻量的 **Raw Image** 组件。**Raw Image** 不支持九宫格切图等高级精灵特性，但具备原生的 UV 坐标动画偏移控制。

## 使用 TextMesh Pro 打造专业级文本排版

在 Unity 2021 LTS 中，**TextMesh Pro** 已成为全引擎标配的官方默认文本组件。相较于 Unity UI 早期的旧版 UI Text 与 Text Mesh 系统，它提供了对文本格式排版与布局更加精细的控制。TextMesh Pro 包含以下功能特性：
- 字符间距、词间距、行高与段落留白精细微调（Character, word, line, and paragraph spacing）
- 字距微调与两端对齐文本（Kerning and justified text）
- 超链接与富文本标签（Links and Rich Text tags）
- 支持多种字体与图集图标混排（Support for multiple fonts and sprites）
- 自定义样式以及结合[自定义着色器（Shaders）](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/Shaders.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)实现高级文本渲染（Custom styles and advanced text rendering with custom shaders）

在上述 **Button** 示例中，名为 `Text(TMP)` 的子对象挂载了 **TextMesh Pro – Text(UI)** 组件，明确决定了文本的外观呈现。

默认情况下，一个 **TextMesh Pro UI Text GameObject** 包含以下组件：
- **Rect Transform**：控制 GameObject 在 Canvas 上的位置与尺寸
- **Canvas Renderer**：在 Canvas 上渲染该 GameObject
- **TextMesh Pro script**（TextMesh Pro 脚本）：包含要显示的文本内容，以及控制其外观表现与行为的各项属性
- **Material**（材质）：使用 TextMesh Pro 着色器之一来进一步控制文本的外观

![](media/image73.jpeg)
_关于 TextMesh Pro UI 组件的详细概览，请参阅官方文档中的 [UI Text GameObjects](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/TMPObjectUIText.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)_

## 可复用 UI 元素：预制件

当你在 Scene 视图中创建新的 UI GameObject 时，它仅归属于该场景。你可以复制该对象，但后续进行修改时对每一个实例都必须手动处理。因此在制作 UI 时，重复创建元素往往极其低效。

取而代之，可以使用 Unity 的预制件（Prefab）系统。它能让你一次性修改多个重复实例。

### 创建与编辑预制件

Unity 的预制件系统允许你将一个 GameObject——连同其身上的所有组件、属性以及子 GameObject——创建、配置并保存为一个可复用的资产（Asset）。

**Prefab Asset**（预制件资产）充当模板，你可以从中创建新的预制件实例。这些资产可以在不同场景或其他项目之间共享，无需重新配置。

要使用预制件，只需将常规 GameObject 从 Scene 视图拖入 Project 视图中。然后在弹出的提示窗口中创建预制件，对于全新的预制件选择 **Original Prefab**（原始预制件），或者选择 **Prefab Variant**（预制件变体，若仅覆盖已有预制件的属性值）。其图标在 Hierarchy 视图中将变为蓝色小方块。

![](media/image74.jpeg)
_创建预制件：为新预制件或预制件变体选择 Original Prefab 选项_

与 Unity 中的所有资产一样，预制件也是可以编辑的。你既可以按单个对象为基准单独修改某个实例，也可以一次性将广泛的修改应用到该预制件的所有实例上。这让修复对象错误、替换美术素材以及进行其他风格调整变得更加容易。

修改后的预制件实例在其被覆盖的属性旁边会显示一条蓝线。这些蓝线标明了该实例与原始预制件存在差异的每一处位置。你可以通过 **Overrides** 下拉菜单一览所有这些修改差量。

覆盖的修改可以通过 **Apply** 命令传递给原始 Prefab Asset。这同样会使更改同步到所有其他预制件实例上。

你也可以选择 **Revert** 选项来恢复原始预制件的数值。否则，只需将修改后的实例保留在场景中即可。

![](media/image75.jpeg)
_3D 资产预制件的 Overrides 下拉窗口_

可以通过预制件在 Project 中的位置对其进行编辑，或者点击 Hierarchy 中预制件右侧的小箭头进行编辑。进入 [Prefab Mode](https://docs.unity3d.com/Manual/EditingInPrefabMode.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)（预制件模式）后，你编辑的将是原始预制件。场景的上下文环境将被移除或显示为灰色置灰状态。

在 Unity UI 中，这种工作流在快速修改可复用元素时非常高效。你可以编辑单个元素，然后观察这些修改自动传播到各个实例中。以下示例演示了基础用法：
- Hierarchy 视图中的预制件在 Project 中配置了模板资产。你可以根据需要复用任意多次，并在上下文中修改[原始预制件](https://docs.unity3d.com/Manual/EditingInPrefabMode.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。
- 血条预制件的颜色更改为橙色，并在退出 Prefab Mode 时保存更改。
- 更改将应用到任何场景中使用该预制件的所有元素。

![](media/image76.jpeg)
_在 Unity UI 中使用预制件系统_

### Nested Prefabs（嵌套预制件）

[Nested Prefabs](https://docs.unity3d.com/Manual/NestedPrefabs.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 允许你将预制件相互插入以构建更大的预制件。可以将其想象成一座由较小预制件（例如房间和家具）构成的建筑。Nested Prefabs 有助于将资产的开发拆分给由多位美术师和开发者组成的团队，使他们能够同时并行处理内容。

### Prefab Variants（预制件变体）

[Prefab Variants](https://docs.unity3d.com/Manual/PrefabVariants.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 允许你从其他预制件衍生出新的预制件。当你需要一组预设的预制件变体时（例如具有不同属性或材质的敌人角色变体），它们非常有用。

要创建变体，只需将现有预制件拖入 Project 视图即可。Prefab Variant 会继承另一个被称为 **Base**（基础预制件）的预制件属性。对 Prefab Variant 进行的覆盖修改将优先于 Base Prefab 的数值。

Prefab Variant 可以将任何其他预制件作为其 Base，包括 **Model Prefabs**（模型预制件）或其他 Prefab Variants。你也可以随时移除所有修改并恢复为 Base Prefab。

Nested Prefabs 与 Variants 非常契合版本控制系统。团队成员可以同时在不同的预制件中工作、提交更新而不会产生冲突，并保留各个不同部分的备份。

## 动画集成

Unity UI 元素（如按钮或滑动条）包含不同的控件状态：**Normal**（普通）、**Highlighted**（高亮）、**Pressed**（按下）、**Selected**（选中）以及 **Disabled**（禁用）。每个控件状态都可以代表一个或多个图形或 Transform 属性，包括：
- 元素的精灵（Sprite）
- 其着色颜色（Tint color）
- 变换属性（缩放 Scale、旋转 Rotation 与位移 Translation）

![](media/image77.jpeg)
_Animation Transition 选项可以创建 Animation Controller_

控件状态之间的过渡可以使用 Unity 的[动画系统](https://docs.unity3d.com/Manual/AnimationOverview.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)实现完全动画化。这是一种强大的机制，允许同时对许多属性进行动画处理。例如，在过渡期间，你可以替换精灵、着色或混合颜色，以及更改缩放比例或位置。

需要注意的是，在 Unity UI 中大量使用动画可能会对性能造成负担，因此请尝试以受控的方式实现动画。你可以在[此处](https://unity.com/how-to/unity-ui-optimization-tips)阅读有关性能的更多信息。

要使用 **Animation Transition mode**（动画过渡模式），需要将 Animator 组件挂载到 **Controller** 元素上。点击 **Auto Generate Animation** 即可创建已预设好状态的 **Animator Controller**。随后保存该资产，新的 Animator Controller 即可立即投入使用。

与大多数 Animator Controller 不同，此控制器存储的是用于过渡的动画。因此，如果你选择挂载了 Animator Controller 的 **Button** 元素，便可以在 Animation 窗口（**Window > Animation**）中编辑该 Button 的控件状态动画。

你可以使用 **Animation Clip** 弹出菜单选择所需的剪辑，包括 **Normal**、**Highlighted**、**Pressed** 和 **Disabled**。如果你想将同一系统用于其他 UI 相关效果（例如全屏过渡），可以采用相同的方式为整个 Rect Transform 制作动画。更多技巧可参阅[官方文档](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/HOWTO-UIScreenTransition.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。

## 使用 Unity UI 进行功能灰模搭建

作为 UI 美术师，你的大部分时间都用于创建视觉资产。与此同时，让 UI 具备实际功能往往是开发者的任务。然而，UI 美术师同样能从为自己的作品添加基础交互性中获益。

功能灰模搭建（在 UI 仍处于原型阶段时）能够有效支持导航流程的测试与设计。这些流程可以通过一些简单的 Unity 组件来实现。

### Unity Events 可视化事件绑定

使用 Unity UI 快速搭建游戏流程原型的一种便捷方式是借助 [Unity Events](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/EventSystem.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。这些事件在特定交互式 UI 元素（如 **Button** 或 **Toggle**）的 Inspector 中公开显示。

Unity Events 可以触发基础的 GameObject 功能（如启用或禁用 GameObject）或调用你自己的自定义函数。它们兼容 GameObject 与 MonoBehaviour 方法，并且同样可以结合 [Visual Scripting 可视化脚本](https://unity.com/features/unity-visual-scripting?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)节点。

![](media/image78.jpeg)
_在 **Button** 和 **Toggle** 组件中，可以通过 Unity Events 添加简易的用户交互_

例如，你无需编写任何代码即可自定义 UI 元素的外观表现。Unity Events 为美术师提供了可在 Inspector 中轻松配置的简易 UI。在 OnClick Unity Event 中，无需编写代码即可触发相应功能。

![](media/image79.jpeg)
_在 OnClick Unity Event 中，无需编写代码即可触发相应功能_

下面这个简单示例模拟了启用 GameObject 的导航流程。OnClick 事件通过调用 `SetActive(true)` 打开名为 `NewPopUp` 的 GameObject，随后禁用当前的 `PopUp` GameObject。

![](media/image80.png)
_你可以在 OnClick Unity Event 界面内触发众多丰富函数_

通过使用 Unity Events，几乎可以为任何简单的功能实现游戏流程——例如激活 GameObject 或修改所附加组件的属性。

![](media/image81.jpeg)
_某些游戏类型严重依赖 UI 流程，例如[《Trivia Crack 2》](https://unity.com/case-study/trivia-crack-2?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)_

如果你希望在不编写额外代码的情况下为 UI 添加额外的特色或功能，可以使用 [Event Trigger](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-EventTrigger.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 组件。该组件提供了来自 **Event System** 的更多丰富事件，并能为每个事件调用所注册的函数。你可以将多个函数分配给单个事件；一旦 Event Trigger 接收到该事件，便会依次调用所有已绑定的函数。

![](media/image82.jpeg)
_该按钮通过 **Event Trigger** 组件连接并激活额外的特效表现_

---

### 推荐阅读

| ![](media/image83.jpeg) | **Unity 游戏设计师攻略手册**<br>*(The Unity game designer playbook)*<br><br>在这本免费电子书中探索在 Unity 中实现 UI 功能的更多途径，其中还包含面向设计师的脚本编写与可视化脚本（Visual Scripting）入门指南。<br><br>[下载电子书（Download the e-book）](https://resources.unity.com/games/game-designer-playbook?ungated=true%3Futm_source&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) |
| :---: | :--- |

| ![](media/image84.jpeg) | **针对移动、主机和 PC 游戏优化 UI**<br>*(Optimize the UI for mobile, console, and PC games)*<br><br>在这两本面向高级 Unity 创作者的免费电子书中，获取针对 Unity UI 的全新优化技巧及更多进阶内容：<br><br>[针对移动端游戏进行优化（Optimize for mobile games）](https://resources.unity.com/games/unity-e-book-optimize-your-mobile-game-performance?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)<br><br>[针对 PC 与主机游戏进行优化（Optimize for PC and console games）](https://resources.unity.com/games/performance-optimization-e-book-console-pc?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) |
| :---: | :--- |

---

# UI Toolkit：简介与 Flexbox 弹性盒布局

![](media/image85.jpeg)
_使用 Relative（相对）位置的响应式元素定义界面的布局_

UI Toolkit 是 Unity 2021 LTS 及更高版本中用于开发运行时 UI 和编辑器扩展（Editor extensions）的功能、资源与工具的集合。它赋能设计师和美术师创建、调试和优化用户界面，并控制界面的呈现方式与交互方式。

UI Toolkit 专为极致性能和可复用性而量身打造，其工作流与创作工具深受标准 Web 技术的启发。如果 UI 设计师和美术师已经具备网页设计经验，会对它感到十分亲切。

目前，Unity 编辑器本身的 UI 就采用了 UI Toolkit，许多 Unity 功能包和特性的界面也是用它制作的。虽然对运行时界面的支持推出时间较晚，但它已经被用于游戏内 UI，例如 Mechanistry 出品的 **Timberborn**（木匠朋克），你可以在[本书末尾](#经典商业案例研讨timberborn木匠朋克与-ui-toolkit-迁移之旅)阅读有关该案例的更多信息。

虽然 UI Toolkit 的目标是成为 UI 开发的推荐 UI 系统，但它在 Unity 2021 LTS 中并未包含 Unity UI 所支持的某些功能。这使得 Unity UI 系统在某些用例和历史遗留项目中仍然是更合适之选。

有关更多信息，请参阅 [Comparison of UI systems in Unity](https://docs.unity3d.com/Manual/UI-system-compare.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)（Unity 中的 UI 系统对比）。

## UI Toolkit 工作流

使用 UI Toolkit 构建的每个界面都涉及多个协同工作的组成部分：

- **UI Document (UXML)：** 该[资产](https://docs.unity3d.com/Manual/UIE-UXML.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)引用 Unity 可扩展标记语言（UXML）。受 HTML、XAML 和 XML 的启发，它定义了用户界面的结构，并保存有关布局层级树（Hierarchy）的信息。可以使用内联样式规则（Inline style rules）和样式表对其进行样式化。  
  - 通过 **Assets > Create > UI Toolkit > UI Document** 创建该资产。该资产会添加到你的项目文件夹中，随后即可在 UI Builder 中打开。
- **Style Sheet (USS)：** 该[资产](https://docs.unity3d.com/Manual/UIE-USS.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)引用 Unity 样式表（USS）。受 HTML 中的层叠样式表（CSS）启发，它包含有关样式属性的级联规则，这些规则可以影响 UXML 的视觉布局。  
  - 通过 **Assets > Create > UI Toolkit > Style Sheet** 创建该资产。该资产会添加到你的项目文件夹中，随后可以添加到 UI Builder 中已打开的 UXML 文件中。
- **Theme Style Sheet (TSS)：** 该资产是 TSS 和 USS 文件的集合，用于确定要使用哪些 **Panel Settings**（见下文）。

为了在 Scene 视图中正确呈现这些资产，它们需要与以下组件和资产协同工作：

![](media/image86.jpeg)
_要显示 UI Toolkit 界面，GameObject 必须挂载一个带有 Panel Settings 资产和 Visual Tree 资产 (UXML) 的 UI Document 组件_

- **UI Document Component：** 该[组件](https://docs.unity3d.com/Manual/UIE-render-runtime-ui.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)定义将显示哪个 UXML，并将该 UI Toolkit 资产连接到 GameObject。可以在编辑器的 Hierarchy 中将其添加到 GameObject 上，并指定要使用的 Panel Settings。**Sort Order** 字段决定了该文档相对于使用相同 Panel Settings 的其他 **UI Document** 的显示层级。  
  - 使用 Inspector 中的 **Add Component** 菜单将此组件添加到 GameObject，或者在 Hierarchy 中右键单击并选择 **UI Toolkit > UI Document**，这将自动指定 Panel Settings。
- **Panel Settings：** 该[资产](https://docs.unity3d.com/Manual/UIE-Runtime-Panel-Settings.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)定义在运行时如何实例化和可视化 UI Document 组件。可以拥有多个 Panel Settings 以启用不同风格的 UI。例如，如果你的游戏包含 HUD 或小地图，这些特殊的 UI 都可以拥有各自独立的 Panel Settings。  
  - 通过 **Assets > Create > UI Toolkit > Panel Settings Asset** 单独创建该资产。该资产会添加到你的项目文件夹中，随后即可添加到 GameObject 上的 UI Document 组件中。

保存到 Assets 文件夹后，美术师和设计师即可在 [UI Builder](https://docs.unity3d.com/Manual/UIBuilder.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)（**Window > UI Toolkit > UI Builder**）中处理 UXML 和 USS 文件。UI Builder 是一款可视化工具，可帮助创作者在无需编写代码的情况下构建和编辑界面。

与 Unity UI 不同，UI Toolkit 元素不会直接出现在 Scene 视图中。UI 美术师的大部分时间将在 UI Builder 中度过，其中包括在运行时预览 Game 视图的选项。

## Flexbox 基础

UI Toolkit 基于 [Yoga](https://yogalayout.com/) 定位视觉元素，Yoga 是一个实现了 [Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) 子集的 HTML/CSS **布局引擎（Layout engine）**。如果你不熟悉 Yoga 和 Flexbox，本章将帮助你快速掌握 UI Toolkit 布局引擎背后的原理。

Flexbox 架构非常适合开发复杂、条理分明的布局。它具备以下几大优势：

- **响应式 UI（Responsive UI）：** Flexbox 将所有内容组织成盒子（Boxes）或容器（Containers）的网络。你可以将这些元素嵌套为父级与子级，并使用简单的规则在屏幕上对它们进行空间排列。子元素会自动响应其父容器的变化。响应式布局能够自适应不同的屏幕分辨率和尺寸，让你更轻松地适配多平台。
- **条理化复杂度（Organized complexity）：** 样式定义了控制视觉元素美学数值的简单规则。一种样式可以同时应用于数百个元素，其改动会立即反映在整个 UI 上。这让 UI 设计围绕着一致的可复用样式展开，而不是单独调整单个元素的外观。
- **解耦逻辑与设计（Decoupled logic and design）：** UI 布局和样式与代码解耦。这有助于设计师和开发者并行工作而不会破坏依赖关系，每个团队都可以专注于自己最擅长的事情。

![](media/image87.jpeg)
_解耦逻辑与设计：程序员将视觉元素连接到实际的游戏逻辑（如底部所示），而设计师则专注于为其定义样式（顶部 UI Builder）_

## 视觉元素

在 UI Toolkit 中，每个界面的基本构建块都是其视觉元素（Visual elements）。视觉元素是每个 UI Toolkit 元素（按钮、图像、文本等）的基类。可以将其视为 UI Toolkit 中对标 GameObject 的概念。

一个或多个视觉元素构成的 **UI 层级树（UI Hierarchy）** 被称为[视觉树（Visual Tree）](https://docs.unity3d.com/2021.2/Documentation/Manual/UIE-VisualTree.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。

![](media/image88.png)
_视觉树的简化 UI 层级结构_

在 UI Toolkit 中，多个视觉元素的组合保存在带有 **.uxml** 扩展名的 [UI Document](https://docs.unity3d.com/ScriptReference/UIElements.UIDocument.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 文件中。一个 [UXML](https://docs.unity3d.com/Manual/UIE-UXML.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 文件包含与层级结构相关的信息，以及视觉元素的样式和布局。

要构建你的首个 UI Toolkit 界面，请从 **Assets** 菜单中创建新的 UI Document（**Create > UI Toolkit > UI Document**）。你可以从 **Project** 窗口打开该文件，也可以直接在 **UI Builder**（**Window > UI Toolkit > UI Builder**）中打开。

![](media/image89.jpeg)
_从 Assets 菜单（左）或 UI Builder（右）创建新的 UI Document (UXML) 文件_

> [!TIP]
> **提示：UI Builder 文档（Tip: UI Builder documentation）**
>
> [UI Builder 官方微站点](https://docs.unity3d.com/Packages/com.unity.ui.builder@1.0/manual/index.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 包含[界面概述（Interface overview）](https://docs.unity3d.com/Packages/com.unity.ui.builder@1.0/manual/uib-interface-overview.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)，以便你更好地熟悉该窗口的界面。如果你刚接触 UI Builder，请参阅[入门指南（Getting started）](https://docs.unity3d.com/Packages/com.unity.ui.builder@1.0/manual/uib-getting-started.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)部分。
> 
> ![](media/image90.jpeg)
> _UI Builder 窗口概览：在[官方文档](https://docs.unity3d.com/Packages/com.unity.ui.builder@1.0/manual/uib-interface-overview.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)中获取更多详细信息_
> 
> - **Style Sheets：** 管理包含用于为元素设置样式的规则集的 USS Style Sheets（参见 [UI Toolkit：样式系统章节](#ui-toolkit样式系统)）。
> - **Hierarchy：** 在 UXML 文档的 UI Hierarchy 中选择、重新排序、重新指定父级、管理或添加新元素。
> - **Library：** 从此处将预置的新元素添加到 Hierarchy，或实例化其他 UI Document (UXML)。
> - **Viewport：** 预览你的 UI Document，并直接在 Canvas 上直观地选择或定位元素。
> - **Inspector：** 用于更改所选 Hierarchy 元素或选择器的属性和样式属性。
> 
> ![](media/image91.jpeg)
> _在 UI Builder 窗口中查看层级树与 Inspector 分区_
> 
> 若要逼近运行时的 UI 效果，请在 Hierarchy 中选择当前加载的 UI Document (UXML) 并勾选 **Match Game View**。这会将 Viewport 的尺寸调整为项目的 Reference Resolution（参考分辨率）。请记住，修改此参数不会影响 UI 文件本身，仅影响可视化预览。

在深入探索 UI Toolkit 之前，你需要了解 **Flexbox 布局（Flexbox Layout）** 的基础知识，这些知识可以在 UI Builder 中通过基础视觉元素进行演示。

你可以将视觉元素从 **Library** 拖入 **Hierarchy 视图**，并将它们排列成父子关系。在 Flexbox 布局中，修改父级（Flex 容器）会影响其子级（Flex 子项）。

使用 Flexbox 需要理解如何根据引擎规则在界面中排列元素。让我们来看看 Inspector 中影响视觉树的一些常用设置。

## 定位视觉元素

在设计 UI 原型时，将每个屏幕视为一组独立的视觉元素。思考如何将它们拆解到视觉树层级结构中。

在下面的示例中，一个大型视觉元素可以代表左侧的菜单栏，单独的子级视觉元素则代表各个按钮。

![](media/image92.jpeg)
_将原型（左）与 UI Builder 中的线框图（右）进行对比：视觉元素根据参考图进行分配、定位与调整尺寸_

在定义子级视觉元素时，UI Builder 提供了两种位置选项：

- **Relative positioning（相对定位）：** 这是新视觉元素的默认设置。子元素遵循父容器的 Flexbox 规则。例如，如果父元素的 **Direction** 设置为 **Row**，子视觉元素就会从左到右自行排列。  
  相对定位会根据以下规则动态调整元素的大小并移动元素：
  - **父元素的大小或样式规则：** 如果你修改父元素的 **Padding** 或 **Align > Justify Content** 设置，其子元素会根据这些更改进行自我调整。
  - **子元素自身的大小和样式规则：** 如果子视觉元素拥有自己的最小或最大尺寸设置，布局引擎也会尽力遵循这些设置。

UI Toolkit 会处理父元素与子元素之间的任何冲突（例如，如果子元素的最小宽度大于其容器，就会导致溢出 overflow）。

- **Absolute positioning（绝对定位）：** 在此模式下，视觉元素的位置锚定到父容器，类似于 Unity UI 在 Canvas 上的工作方式。诸如 Margins（外边距）或 Maximum Size（最大尺寸）等规则仍然适用，但它不再遵循来自父级的 Flexbox 规则。该元素会直接覆盖在父容器之上。  
  绝对定位的元素可以使用 **Left**、**Top**、**Right** 和 **Bottom** 设置作为锚点。例如，将 Right 和 Bottom 设为 0，即可将按钮固定在父容器的右下角。
![](media/image93.jpeg)
_左侧的蓝色视觉元素采用 Relative 位置，父元素使用 Row 作为 Flex: Direction。右侧的蓝色视觉元素使用 Absolute 位置，忽略父元素的 Flexbox 规则_

> [!TIP]
> **提示：定位（Tip: Positioning）**
>
> 对于常驻可见、具有复杂分组或包含多个子元素的组件，你通常会使用相对定位（Relative positioning）。
>
> 绝对定位（Absolute positioning）可用于临时 UI（如弹出窗口）、铺满元素完整宽高的高复杂背景，或者跟随游戏内其他元素位置的 UI（例如角色的血条）。
>
> 无论是处于绝对定位还是相对定位，你都可以使用 Canvas 视口自由移动元素并调整其位置摆放。

绝对定位与相对定位会直接影响布局引擎如何处理父子视觉元素。

## 尺寸设置

请记住，视觉元素本身仅仅是容器。默认情况下，除非它们填充了已具备特定尺寸的其他子元素，或者你为其设置了特定的 **Width**（宽度）和 **Height**（高度），否则它们不会占用任何空间。

![](media/image94.png)
_Size 尺寸设置面板_

Width 和 Height 字段定义了元素的大小。**Max Width** 和 **Max Height** 限制了它可以扩展的最大上限。同样，**Min Width** 和 **Min Height** 限制了它可以缩小的下限。这些设置会直接影响接下来的 Flex 设置如何根据可用空间调整元素尺寸。

![](media/image95.jpeg)
_视觉元素在创建时不占用空间（参见蓝色选中的元素）：Flex 属性（高亮显示）和尺寸设置定义了其初始大小_

## Flex 弹性设置

在使用相对定位（Relative positioning）时，Flex 设置可以影响元素的大小。建议你多在元素上进行实操实验，以直观理解它们的具体行为。

**Basis** 指的是在发生任何 **Grow**（放大）或 **Shrink**（缩小）比例计算之前，子项的默认宽度和高度：

- 如果 Grow 设置为 1，该元素将占据父元素中所有可用的垂直或水平空间。
- 如果 Grow 设置为 0，元素不会膨胀超出其当前的 Basis（或尺寸）。
- 如果 Shrink 设置为 1，元素将尽可能按需收缩以容纳在父元素的可用空间内。
- 如果 Shrink 设置为 0，元素将不会收缩，必要时会直接发生溢出（overflow）。

![](media/image96.jpeg)
_Basis、Grow 和 Shrink 设置_

上述示例展示了 Basis 如何与 Grow 和 Shrink 选项协同工作：
1. Basis 为 80% 的绿色元素占据了可用空间的 80%。
2. 将 Grow 设置为 1 允许绿色元素扩展至整个空间。
3. 添加黄色元素后，元素超出了可用空间。绿色元素恢复为占据空间的 80%。
4. 将 Shrink 设置为 1 会使绿色元素收缩以容纳黄色元素。
5. 在此状态下，两个元素的 Shrink 值均为 1。它们均等地收缩以容纳在可用空间内。

正如你所见，以像素表示固定尺寸的元素（第 3～5 步中的蓝色盒子）不会对 Basis、Grow 或 Shrink 设置做出任何动态响应。

## 排版方向与折行

**Direction**（排版方向）设置定义了子元素在父容器内如何排列。在 Hierarchy 菜单中位置靠上的子元素排在最前，Hierarchy 末尾的元素排在最后。

**Wrap**（折行）设置告知布局系统元素是应尝试挤在单列或单行中（No Wrap），还是流转出现在下一行或下一列中（Wrap 或 Wrap reverse）。

> [!TIP]
> **提示：计算视觉元素尺寸（Tip: Calculating visual element size）**
>
> 在使用相对定位时，布局引擎结合使用 Size 和 Flexbox 设置来确定每个元素呈现多大。计算视觉元素尺寸的过程包括以下步骤：
> - 布局系统根据 Width 和 Height 属性计算元素的基本尺寸。
> - 布局引擎检查父容器中是否有可用的额外空间，或者其子元素是否已经超出了可用空间。
> - 如果存在可用的额外空间，布局系统会查找 Flex/Grow 设置具有非零值的元素。它根据该比例因子分配额外空间，进而扩大子元素。
> - 如果子元素超出了可用空间，Flex/Shrink 具有非零值的元素将相应缩小尺寸。
> - 随后考虑影响元素最终尺寸的任何其他属性（Min-Width、Flex-Basis 等）。
> - 布局引擎最终应用此解析后的尺寸。

![](media/image97.jpeg)
_UI Builder 中的父子视觉元素，使用相对定位以及不同的 Direction 和 Wrap 组合_

## 对齐设置

Align 设置决定了子元素如何相对于其父元素对齐。在父元素中设置 **Align > Align Items** 可将子元素对齐到起点（start）、居中（center）或末尾（end）。这些选项影响交叉轴（Cross-axis，垂直于 **Flex > Direction** 中的行或列的轴向）。

**Stretch** 选项同样沿交叉轴作用，但尺寸中的 Min 或 Max 数值可能会限制拉伸效果（这是默认选项）。与此同时，**Auto** 选项表明布局引擎可以根据其他参数自动选择其他选项之一。建议你显式选择其中一个选项以便更好地控制布局，Auto 选项主要留给特殊用例使用。

进入 **Align > Justify Content** 可以定义布局引擎如何在父容器内分布子元素之间的间距。这些元素可以紧挨着排列在一起，也可以利用可用空间分散展开。**Flex > Grow** 和 **Flex > Shrink** 设置会直接影响最终的布局结果。

![](media/image98.jpeg)
_应用于 Direction 设置为 Row 的父元素的 Align 和 Justify 设置。请注意，其他位置和尺寸选项也会影响最终输出_

## 外边距与内边距设置

使用 Margin 和 Padding 设置来定义视觉元素及其内容周围的空白空间。Unity 使用了标准 CSS 盒模型（CSS box model）的一种变体，如示意图所示。

![](media/image99.jpeg)
_UI Builder 中具有明确定义的 Size、Margin、Border 和 Padding 设置的视觉元素：具有固定 Width 或 Height 的元素可能会溢出空间_

- **Content Space（内容空间）：** 容纳关键的视觉元素（文本、图像、控件等）。
- **Padding（内边距）：** 定义紧随 Content Space 外围、但在 **Border** 内侧的空白区域。
- **Border（边框）：** 定义 Padding 与 Margin 之间的分界线。它可以着色并设置圆角。如果赋予其厚度，Border 会向内扩展。
- **Margin（外边距）：** 类似于 Padding，但在 Border 之外定义区域。

> [!TIP]
> **提示：外边距（Tip: Margins）**
>
> 在 UI Builder 中，你可以通过 Position 或 Margin 设置来创建空白的边距：
> - 对于采用相对定位（Relative position）的元素，请使用 Margin 设置。
> - 对于采用绝对定位（Absolute position）的元素，请使用 Position 设置。
>
> 在绝对定位中，Position 设置中的 Margins 是从父容器的边缘开始定义的。这对于将元素锚定到角落也非常方便。例如，在 Right 和 Bottom 参数中设置零值，可将元素固定到其 Flex 容器的右下角。

## 背景与图像

在 UI Toolkit 中，任何视觉元素都可以充当屏幕上的图像。只需更换 Background 以显示纹理（Texture）或 Sprite 即可。

你可以填充颜色或图像来更改元素的外观。这在制作线框图（Wireframing）时非常有用。具有对比度的明亮色彩可以展示不同元素并排时的外观，以及它们如何响应其容器的变化。

![](media/image100.jpeg)
_在线框图绘制过程中使用对比鲜明的颜色_

## 可变或固定度量单位

在 UI Builder 中，你会遇到四个定义元素距离和尺寸的参数：

- **Auto：** 这是尺寸和位置的默认选项。布局系统会根据父元素和子元素的信息综合计算元素的值。
- **Percentage（百分比）：** 该单位等于元素容器的百分比，并随着父元素的 Width 和 Height 动态变化。使用百分比可以在处理多种规格尺寸时提供出色的可伸缩性。  
  例如，在 1920x1080 像素的父容器中，设置为 50% 尺寸的子元素将为 960x540 像素。同样，左边距 10% 和上边距 20% 分别代表最左侧的 192 像素和最顶部的 216 像素。
- **Pixels（像素）：** 此选项在针对固定分辨率（例如 Full HD 的 1920x1080）或者专门以像素设置数值（例如 5 像素的 Padding 边界）时非常有用。
- **Initial：** 这会将属性重置回其默认状态（Unity 自身的默认样式规则），忽略当前的样式值。

![](media/image101.jpeg)
_默认 Size 设置以及用像素和百分比定义的尺寸示例_

若要同时对整个 UI 应用缩放规则，UI Toolkit 提供了与 Unity UI 类似的设置。它们可以在 [Panel Settings](https://docs.unity3d.com/2022.2/Documentation/Manual/UIE-Runtime-Panel-Settings.html) 中进行配置。

![](media/image102.jpeg)
_在 UI Toolkit 的 Panel Settings 中，你可以找到与 Unity UI 中类似的缩放选项_

> [!TIP]
> **提示：像素对比百分比（Tip: Pixels versus percentages）**
>
> Inspector 中的许多字段都可以设置为以**像素 (px)** 或**百分比 (%)** 作为度量单位。像素值是绝对的，而百分比是相对于元素的父级而言的。
>
> 如果未指定度量单位，UI Toolkit 假定属性值以像素表示。你可以组合不同的单位来获得理想的效果。例如，对较大的容器元素使用百分比，而对子元素使用像素。
>
> 如果你的目标屏幕宽高比相似但分辨率不同（例如 Full HD 和 4K 分辨率的屏幕），使用百分比会是一个不错的选择。如果你想描述一个相对于屏幕尺寸在横向或纵向模式下都能正常运作的元素（比如占据左上角 10% 面积的元素），它们也会很有帮助。如果你有绝对最小值限制（例如按钮或 Margin 不能小于特定宽度），请使用像素作为单位。

## 拓展资源

UI Toolkit 使用了定制版的 [Yoga](https://yogalayout.com/)，它是 Flexbox 布局引擎的一种实现。由于 Flexbox 和 Yoga 是 Web 和移动应用开发中的现成行业标准，网络上有极其丰富的可用资源。

请参阅以下页面与文章：
- [UI Toolkit at runtime: Get the breakdown](https://blog.unity.com/technology/ui-toolkit-at-runtime-get-the-breakdown)（Unity 官方技术博客）
- [Yoga official documentation](https://yogalayout.com/)（Yoga 官方文档）
- [CSS-Tricks guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)（CSS-Tricks Flexbox 指南）

---

<a id="ui-toolkit样式系统与-unity-字体工作流"></a>
# UI Toolkit：样式系统

![](media/image103.jpeg)

![](media/image104.jpeg)
_在 UI Builder 中设计游戏内界面的视觉样式_

在使用视觉元素绘制了一些线框图布局后，你就可以开始为它们添加样式了。样式设计（Styling）是 UI Toolkit 充分展现其全部威力的地方。

为视觉元素添加样式首选通过 [USS](https://docs.unity3d.com/Manual/UIE-USS-Selectors.html) 文件（**Assets > Create > UI Toolkit > StyleSheet**）进行。它们是 Unity 中对标 Web CSS 文件的等价物，并采用相同的基于规则的格式。它们还为设计过程增添了灵活性。

USS 文件可以定义元素的尺寸、颜色、字体、行距、边框以及位置。恰当的样式设置可以渲染出锐利、清晰的视觉元素，从而减少对过多纹理的需求。

## UI Builder

UI Builder 界面允许美术师和设计师在构建 UI 的过程中实时将其可视化呈现。

在左上角的 Style Sheets（样式表）面板中，使用 **Add new selector...**（添加新选择器...）输入框左侧的“**+**”下拉菜单，将 **Style Sheet** 添加到当前 **UI Document** (UXML) 中。通过添加一个或多个 USS 文件来修改视觉元素的外观。

![](media/image105.jpeg)
_在 Style Sheet 面板中添加 USS 文件_

> [!TIP]
> **提示：保存 UI 资产（Tip: Saving UI assets）**
>
> 在 UI Builder 中，从 **Viewport** 菜单（**File > Save**）保存你的更改。这会同时保存所有已打开的 UXML 和 USS 文件。
>
> 与 Unity UI 不同的是，当你在 UI Toolkit 中主动进行修改时，游戏依然可以在编辑器中运行。请留意 UI Builder 画布标题栏中文件名旁边的星号（*）；这表示存在未保存的更改。
> 
> ![](media/image106.jpeg)
> _新 UXML 文档的 Canvas：使用 Color 和 Image 选项调整其外观_

## 画布背景

启用 Canvas background（画布背景）可以帮助你在纯色或背景图像之上直观查看元素的样式效果。在 Hierarchy 面板中选择 UXML 文件，然后选择接近最终 UI 界面的画布背景，以便在具体语境中评估样式变化。

Canvas 背景提供了几种不同的选项：
- **Background Color（背景色）：** 代表游戏环境的特定阴影或色调
- **Image（图像）：** 使用此选项选择 Sprite 或纹理作为背景（对于复刻原型界面或参考美术非常有用）
- **Camera（摄像机）：** 在背景中显示当前的游戏画面

## 视口设置

若要导航工作区域，可以调整缩放级别（在 25%～500% 之间），或者选择 **Fit Canvas** 选项，该选项会根据当前屏幕空间自动调整缩放。

使用 **Preview**（预览）可以在不误编辑所选元素的情况下可视化呈现 UI。当处于激活状态时，Viewport 还可以显示针对特定鼠标事件（例如悬停 hovering、聚焦 focusing）所应用的样式。

## USS 选择器

Style Sheets 可以跨许多元素和 UI Document (UXML) 共享并应用样式。它们通过 [USS Selectors](https://docs.unity3d.com/Manual/UIB-styling-ui-using-uss-selectors.html)（USS 选择器）实现这一点。你可以在 Style Sheets 上方的输入框中添加新的选择器。

选择器会在视觉树中查询符合给定搜索条件的任何元素。UI Toolkit 随后会将样式更改应用于所有匹配的元素。

![](media/image107.jpeg)
_USS 选择器参考_

USS 选择器可以通过以下方式匹配元素：
- **C# class name（C# 类名）：** 这些选择器按 Type（类型，如 Button、Label、Scroller 等）工作。选择器匹配 Library 面板中的可用类型名称，不带任何特殊字符。C# 类型选择器显示为白色。
- **Assigned name property（指定的名称属性）：** 这些选择器可以为具有相同名称的所有元素应用样式。名称选择器带有前导井号“**#**”，并显示为蓝色。
- **USS Style Classes（USS 样式类）：** 你可以将样式类选择器任意应用于任何视觉元素。样式类选择器带有前导点号“**.**”，并显示为黄色。

应尽可能使用样式类选择器，而不是按名称或 C# 类匹配元素。你可以将样式类拖放到 Viewport 或 Hierarchy 中，或者从 Inspector 为所选元素指定样式类。

选择器还支持 [pseudo-classes](https://docs.unity3d.com/Manual/UIE-USS-Selectors-Pseudo-Classes.html)（伪类），这些伪类可以针对处于特定状态的元素。伪类由冒号“**:**”表示，用于修饰现有选择器。在下面的示例中，Button 选择器根据指针事件检测处于 :hover 或 :focus 状态的元素。

![](media/image108.jpeg)
_使用不同选择器设置样式的按钮_

在这里，test.uss 样式表演示了不同的选择器如何应用于一组 Button 元素：
- 名为 Button 的 **C# Class Selector**（白色）将 Hierarchy 中的所有 Button 格式化为红色背景。
- 名为 #button-play 的 **Name Selector**（蓝色）搜索所有名称为“button-play”的元素。然后它为这些元素应用橙色背景（替换来自另一个选择器的样式）。
- 名为 .green-button 的 **Style Class Selector**（黄色）手动添加到最后一个按钮上。这会替换之前的样式并将背景着色为绿色。
- 这些选择器中的每一个都有用于 :hover 和 :focus 的 **pseudo-classes**（绿色）。它们允许你在鼠标指针悬停或聚焦于按钮时定义不同的样式。

如果一个元素具有多个匹配的选择器，则具有最高 [specificity](https://docs.unity3d.com/Manual/UIE-USS-Selectors.html#selector-specificity)（特异性/权重）的选择器优先。名称选择器比类选择器更具特异性，而类选择器比 **C# Type Selectors**（C# 类型选择器）更具特异性。你可以在[官方文档](https://docs.unity3d.com/Manual/UIE-USS-Selectors.html#determining-selector-precedence)中了解有关选择器优先级的更多信息。

> [!TIP]
> **提示：选择器（Tip: Selectors）**
>
> 点击 Hierarchy 标题栏中的竖向省略号（⋮）可以进一步直观查看 UI 元素。
> 
> ![](media/image109.jpeg)
> _在 Hierarchy 中过滤不同的选择器_
>
> 在 Hierarchy 面板中，元素类型旁边会显示额外信息：勾选后会显示 #options-bar 名称选择器和 .options-bar 样式类选择器。
>
> 你可能会注意到某些选择器以 .unity- 前缀开头。这些是应用于所有元素的默认样式。任何已定义的选择器都会覆盖这些值。

![](media/image110.jpeg)
_选择器中被覆盖的属性可以被 Unset_

一旦样式表中有了选择器，你就可以在 Inspector 中修改参数。任何被覆盖的属性都会在 Inspector 的左侧显示一条白条。从右键快捷菜单中选择 **Unset** 可移除更改。选择 **Unset All** 可移除所有更改。

借助众多可用的格式化选项，你可以修改元素和字体的基本外观。在 Unity 2021 LTS 或更新版本中，UI Toolkit 提供了高级样式设置，可以减少对自定义 Sprite 的需求。

UI Builder 可以帮助你为元素添加轮廓描边（outlines）、圆角（rounded corners）、图像调整（image adjustments）以及边框颜色（border colors）。样式设置还可以包括斜角效果（bevel effects）以及更改光标指针图像（cursor image）的能力。

![](media/image111.jpeg)
_UI Toolkit 提供了几种不需要额外纹理的样式效果_

> [!TIP]
> **提示：Inspector 中的样式（Tip: Styles in the Inspector）**
>
> 在 Inspector 中，你可以直观查看所选元素的匹配选择器。
>
> 位于列表底部的选择器具有最高优先级。展开详细信息以查看正在更改的样式参数。
> 
> ![](media/image112.jpeg)
> _选中的视觉元素在 Inspector 中显示其匹配的选择器_
> 
> 使用 **Add Style Class to List** 按钮为元素添加现有样式类（以黄色“**.**”开头）。
> 
> 在 UI Builder 中，最初可以通过使用内联样式创建元素开始（参见下文的覆盖样式）。当元素数量尚少时，可以自由尝试。
> 
> 随着 UI 变得越来越复杂，使用 Style Sheets 来管理样式将变得更加轻松。使用 **Extract Inlined Styles to New Class** 从现有设置创建新的样式类。这可以有效地将内联样式转换为 USS 选择器。
> 
> ![](media/image113.jpeg)
> _从此菜单在元素的 Inspector 中将内联样式转换为可复用的选择器_

## 覆盖样式

规则就是用来被打破的。每当你为 UI 元素定义样式类时，总会出现特例。

例如，如果你有一组 Button 元素，无需为每个按钮分别创建新的选择器。这会违背让样式具有可复用性的初衷（便捷性）。

作为替代，你可以将相同的样式应用于所有按钮，然后覆盖每个按钮独有的特定部分（例如，每个 Button 元素可以覆盖 **Background > Image** 以使用其自己的图标）。这些覆盖被称为 **UXML inline style**（UXML 内联样式）属性。属性旁边的白线即代表覆盖。

> [!TIP]
> **提示：内联样式优先于选择器（Tip: Inline styles take precedence over Selectors）**
>
> 内联样式始终优先于选择器。因此，如果你不确定为什么应用了选择器后样式却没有更新，检查该元素以查看是否存在任何覆盖属性会很有帮助。

![](media/image114.jpeg)
_如果无需作为可复用样式的一部分，可以直接在内联中覆盖设置_

在修改样式选择器时，请确保在 **Style Sheet** 面板中选择 **Style Class**——而不是从 Hierarchy 中选择视觉元素。否则，你将修改特定元素的内联样式，而不是样式类本身。

![](media/image115.jpeg)
_在 Inspector 中双击样式类以确保其处于激活状态_

你可以在 Inspector 中双击样式类以取消选择元素并改为选择样式选择器。

如果你直接在内联中编辑视觉元素而不是使用其选择器，你有两种选择：
- 在属性名称或属性组上右键单击，然后选择 **Unset**。**Unset All** 会移除该元素的所有覆盖属性。

![](media/image116.jpeg)
_右键单击属性以使用 Unset 或 Unset All 移除覆盖或内联样式_

- 使用 **Extract Inlined Styles to New Class** 选项将这些覆盖转换为新的选择器。在文本字段中写入选择器名称，并附带正确的前导字符（如果适用）。

> [!TIP]
> **提示：来自代码的内联样式（Tip: Inlined Styles from code）**
>
> 可以使用 C# 代码定义和覆盖样式。当内容是程序化生成时，程序员会实现所谓的 **C# Inlined Styles**（C# 内联样式）。
>
> 设想一个玩家可以使用来自社交媒体的头像照片的游戏应用程序。开发者可以自动从社交媒体 API 检索照片，然后覆盖玩家头像元素中选择器的图像。这是只能通过 C# 完成的样式定制示例。
>
> UI 设计师应与开发团队紧密配合，以顺利将这些高级样式功能整合到他们的项目中。

## 命名规范

鉴于开发团队将引用构成界面的相同 UXML 和 USS 资产，对视觉元素和 Style Sheets 都采用命名规范非常重要。命名规范有助于在 UI Builder 中保持层级结构的条理性。

你可以按 Type 和/或 Name 查询视觉树元素以检索元素（“root”代表树的根基）。

![](media/image117.png)
_你可以按 Type 和/或 Name 查询视觉树元素以检索元素（“root”代表树的根基）_

程序员通常会使用字符串标识符来查询视觉元素和 Style Sheets。命名规范总体上可以减少错误并提高代码的可读性。

虽然不是强制性的，但我们建议为视觉元素和 Style Sheets 采用 **Block Element Modifier**（BEM，块-元素-修饰符）命名规范。一目了然，元素的 BEM 风格名称可以告诉你它的作用、出现的位置以及它与周围其他元素的关系。

**BEM 命名示例：**
```css
menu__home-button 
menu__shop-button 
menu__shop-button--small 
button-label 
button-label--selected
```

这些示例使用了连字符分隔（又称 Kebab case 短横线命名法），这在 CSS 命名中很常见。团队可以决定哪种命名方案最适合他们，但应力求在项目早期做出选择并在之后保持一致。

在[这篇文章](https://www.freecodecamp.org/news/css-naming-conventions-that-will-save-you-hours-of-debugging-35cea737d849/)以及 [UI Toolkit 文档](https://docs.unity3d.com/Manual/UIE-USS-WritingStyleSheets.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)中阅读有关 CSS 命名规范的更多信息。

> [!TIP]
> **提示：命名规范（Tips: Naming conventions）**
>
> 以下是有效命名的一些指导原则：
> - 保持名称简短明了（避免歧义）。
> - 避免过于冗长或描述性的名称。
> - 为整个团队共享并维护一份命名规范指南。
> - 避免可能发生变化的名称/修饰符（例如，当配色方案尚未最终确定时，使用“button--quit”而不是“button--red”）。
> - 将这些规范扩展到美术资产，例如与 UI Toolkit 界面关联的 Sprite 和纹理。

### 推荐阅读

| ![](media/image118.jpeg) | **创建 C# 风格指南：编写更整洁的可扩展代码**<br>*(Create a C# style guide: Write cleaner code that scales)*<br><br>如果你或你的团队希望优化关键编码规范以使项目更具可扩展性，请查阅我们的免费电子书《Create a C# style guide: Write cleaner code that scales》。根据需要使用本指南来帮助规范你的代码风格和命名规范。<br><br> [下载电子书（Download the e-book）](https://resources.unity.com/games/create-code-style-guide-e-book?ungated=true%3Futm_source&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) |
| :---: | :--- |

---

## 动画与视效

从 Unity 2021 LTS 开始，UI Toolkit 包含了一项名为 [USS transitions](https://docs.unity3d.com/2021.3/Documentation/Manual/UIE-Transitions.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 的功能。这些过渡允许你在更改样式时创建动画。

> [!NOTE]
> USS 过渡只能与 Style Sheet 中的 USS 选择器结合使用（不能与内联样式结合使用）。

![](media/image119.jpeg)
_借助 Flexbox 属性，你可以制作在被选中时变大的元素动画（底栏的其他元素缩小至可用空间）。此图来自 Dream Games 的 Royal Match，但在 UI Toolkit 示例项目的菜单栏中也使用了类似的效果_

<a id="过渡动画系统uss-transitions"></a>
## 过渡动画

在展示过渡动画时，请至少使用两种样式。这样，它们可以代表之前和之后的状态。

想想 Button 的伪类之间的过渡——在 .green-button 类选择器上的 :hover 伪类。每种样式都有自己的尺寸和颜色。

要在鼠标悬停状态下定义过渡，请选择 .green-button:hover 选择器，然后设置位于 Inspector 底部的 Transition Animations。结果就是一个随你的指针移动而产生动画的 Button。

![](media/image120.jpeg)
_你可以使用 Transition Animations 在样式之间进行插值_

Transition Animation 支持通过以下选项在样式之间进行插值：
- **Property（属性）：** 这决定了要插值的内容。默认设置为 **all**，但你可以在下拉列表中选择特定属性。在上述示例中，:hover 状态的 Property 包含 Color 和 Transform。随着鼠标指针悬停在 Button 上，Button 会变大并变为蓝色。请参阅[完整的属性列表](https://docs.unity3d.com/2021.3/Documentation/Manual/UIE-USS-Properties-Reference.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。
- **Duration（时长）：** 这是过渡的长度，以秒或毫秒表示。为了使其可见，Duration 必须设置为大于 0。
- **Easing Function（缓动函数）：** 选择能够近似自然运动（加速、减速、弹性等）的缓动函数。这种函数使动画看起来比简单的线性插值更加生动自然。

![](media/image121.jpeg)
_使用此速查表帮助你直观呈现可用函数（可视化由 https://easings.net/ 提供）_

- **Delay（延迟）：** 以秒或毫秒定义，指定在开始过渡之前等待多长时间。
- **Add Transition（添加过渡）：** 新状态的每个属性都可以单独设置动画，并具有不同的时长、延迟和缓动效果。

点击 Add Transition 按钮可以串联另一个 Transition Animation。这使得可以同时触发多个重叠的过渡，使它们更加自然且不那么生硬机械。

> [!TIP]
> **提示：过渡事件（Tip: Transition events）**
>
> 可以为正在制作动画的视觉元素添加 [Transition events](https://docs.unity3d.com/2022.1/Documentation/Manual/UIE-Transition-Events.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)（过渡事件）的回调。它们用于支持更高级的工作流，例如时序编排（sequencing）或循环（looping）。
>
> 以下是一些常见的过渡事件以及它们何时发送的说明：
> - [TransitionRunEvent](https://docs.unity3d.com/2022.1/Documentation/ScriptReference/UIElements.TransitionRunEvent.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)：在创建过渡时发送
> - [TransitionStartEvent](https://docs.unity3d.com/2022.1/Documentation/ScriptReference/UIElements.TransitionStartEvent.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)：在过渡的延迟阶段结束且过渡开始时发送
> - [TransitionEndEvent](https://docs.unity3d.com/2022.1/Documentation/ScriptReference/UIElements.TransitionEndEvent.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)：在过渡结束时发送
> - [TransitionCancelEvent](https://docs.unity3d.com/2022.1/Documentation/ScriptReference/UIElements.TransitionCancelEvent.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)：在过渡被取消时发送
>
> 在[官方文档](https://docs.unity3d.com/2021.2/Documentation/Manual/UIE-Transitions.html)中了解有关 USS Transitions 的更多信息。

## 摄像机渲染纹理

默认情况下，UI Toolkit 界面是最后渲染的。它们始终作为覆盖层（overlay）显示在场景中 GameObjects 的顶层。

将 UI 与游戏世界整合可能需要一些特殊的设置。设想以下场景：
- 你的应用程序有一个需要显示 UI 的 3D 游戏内显示器。
- 你想要在 UI Toolkit 元素的前面显示 GameObject。
- 你需要为 UI 应用后处理（post-processing）或着色器效果（shader effects）。

当面临这些情况时，你可以使用 Render Textures（渲染纹理，Unity 在运行时更新的纹理）。它们通过一台摄像机将渲染的帧输出到纹理而不是直接在屏幕上显示结果来工作。

要创建 Render Texture，请选择 **Assets > Create > Render Texture**。

![](media/image122.jpeg)
_调整 UI Document 中的 Panel Settings 资产，将 Target Texture 发送到新的 Render Texture_

在当前 UI Document 的 **Panel Settings** 中将该资产设置为 **Target Texture**。UI 会输出到 Render Texture，而不是直接输出到显示器。

一旦掌握了 Render Texture 的全部应用范围，你就可以：
- 将 Render Texture 应用于前景视觉元素
- 将 Render Texture 显示为 Unity UI Canvas 的 Raw Image
- 在任何 3D 网格（Mesh）上使用 Render Texture 作为材质纹理

你能够在视觉元素前面渲染 GameObject，或者应用原本可能无法显示的后处理和着色器效果。

![](media/image123.jpeg)
_Render Texture 设置_

需要注意，Render Textures 的开销相对较高。请谨慎使用它们，并与开发者合作进行性能优化。在游戏中具有全屏界面且没有其他游戏玩法元素运行的区域，以这种方式添加额外效果不应造成任何重大性能问题。

![](media/image124.jpeg)
_Render Textures 可以展示后处理效果，例如镜头畸变（Lens Distortion）和晕影（Vignette）。你还可以将相同的纹理应用于 3D 网格中的材质_

## 主题

利用 UI Toolkit 通过 **Theme Style Sheets** (TSS) 自定义你的游戏界面（通过 **Create > UI Toolkit > TSS theme file**）。如果你想制作 UI 的季节性版本或提供不同的颜色样式，TSS 文件可以简化此过程。

TSS 文件是类似于常规 USS 文件的资产文件。它们提供了定义你自己自定义主题的起点，由 USS 选择器以及 Property（属性）和 Variable（变量）设置组成。

![](media/image125.jpeg)
_图像上的顺序：首先，Halloween TSS 继承自 Unity Default Runtime TSS，然后它为字体（Fonts）和按钮（Buttons）添加特定于主题的 Style Sheets_

要完善主题的其余部分，请按照以下步骤操作：
1. 复制并重命名你要修改的任何 USS 文件。因此你可以复制 Buttons.uss 并将其重命名为 Halloween-Buttons.uss，用于一组万圣节主题按钮。
2. 将当前 USS 文件替换为其新的主题化副本。使用右键菜单和/或“**+**”菜单添加新的 USS 并移除其原始 USS。
3. 针对新主题进行修改，并覆盖所有受影响的选择器、变量和样式。在 UI Builder 中保存更改。
4. 恢复原始 USS 并移除与 TSS 文件关联的主题化 USS。

![](media/image126.jpeg)
_修改新的 USS 以进行特定于主题的更改_

在运行时，在 **Panel Settings Inspector** 的 **Theme Style Sheet** 字段中[引用](https://forum.unity.com/threads/intended-use-of-theme-style-sheet.1081955/)你的新主题。

## 拓展资源

以下文章可以帮助你在 UI Toolkit 中创建你的首个运行时 UI：
- [How to create a runtime UI](https://docs.unity3d.com/2022.2/Documentation/Manual/UIE-HowTo-CreateRuntimeUI.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)（如何创建运行时 UI）
- [Getting started with UI Toolkit at runtime](https://blog.unity.com/technology/ui-toolkit-at-runtime-get-the-breakdown)（UI Toolkit 运行时入门指南）

---

# Unity 中的字体系统工作流

从 Unity 2021 LTS 开始，Unity UI 和 UI Toolkit 都已内置于编辑器中。然而，它们支持的字体系统略有不同。

UI Toolkit 使用 **TextCore**，这是一种基于驱动 Unity UI 的 [TextMesh Pro](https://docs.unity3d.com/Manual/com.unity.textmeshpro.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 的字体渲染技术。TextCore 和 TextMesh Pro 均提供高级样式设计功能，并能在各种字号和分辨率下干净利落地渲染文本。它们利用了[有向距离场（Signed Distance Field，简称 SDF）](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.2/manual/FontAssetsSDF.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)字体渲染技术，即使在经过变换和放大时也能生成外观清晰锐利的字体资产。

## 源字体文件

| 比较维度 | Unity UI | UI Toolkit |
| :--- | :--- | :--- |
| **源字体文件（Source font file）** | `.ttf`、`.otf` 和 `.tts` 字体文件 | `.ttf`、`.otf` 和 `.tts` 字体文件 |
| **底层系统（Underlying system）** | TextMeshPro (TMP) | TextCore（基于 TMP） |
| **Assets 菜单（Assets menu）** | …TextMeshPro/Font Asset | …Text/Font Asset |
| **文本资产（Text assets）** | Font Asset Variant、Sprite Asset、Color Gradient、Style Sheet | Font Asset Variant、Sprite Asset、Text Style Sheet |
| **高级设置位置（Advanced settings location）** | 位于 GameObject 的 TextMeshPro 组件中（在 Inspector 内） | 位于 Panel Settings 所使用的 Text Settings 资产中 |

_虽然两套字体系统有相似之处，但它们需要与其各自的 UI 系统配合使用_

虽然官方计划在未来整合这两套字体系统，但目前最佳做法是为 UI Toolkit 和 Unity UI 分别创建独立的 Font 资产。

让我们来看看不同的 Font 资产类型以及它们的用途。

## 源字体文件

最常见的字体格式 **TTF** 和 **OTF** 文件在 Unity 项目中使用之前，需要先转换为 **Font 资产**。导入的源文件会显示各个字体族（Font family）的信息及其渲染选项。

为了确保 Font 资产正确显示，请使用以下设置：
- **Character** 设置为 **Dynamic**
- 勾选启用 **Include Font Data**

![](media/image127.png)
_字体导入设置（Font Import settings）_

> [!NOTE]
> 这些其他导入选项中的许多项都是 Unity UI 中旧版文本系统的历史遗留属性。官方计划将其移除。

要生成对应的 Font 资产，请选择源字体文件，然后导航至 **Assets > Create** 菜单。生成的文件具有不同的图标，具体取决于你选择的 UI 系统。

![](media/image128.jpeg)
_不同的 UI 系统使用不同的 Font 资产_

![](media/image129.jpeg)
_在 Unity UI 中使用为 TextMesh Pro 制作的 Font 资产（上图），以及在 UI Builder 中使用为 UI Toolkit 制作的 Font 资产（下图）_

> [!NOTE]
> UI Builder 中的 Font 字段对于运行时 UI 并非必需。仅需要填写 Font Asset 字段即可。

## 字体资产设置

源字体文件转换完成后，选择该 Font 资产并在 **Generation Settings** 中调整其 **Atlas Population Mode**（图集填充模式）。这会导入 **Dynamic**（动态）或 **Static**（静态）Font 资产：
- **Static（静态）：** 使用此选项在转换期间将 Font 资产预烘焙为纹理。点击 **Face Info** 字段中的 **Update Atlas Texture** 以启动 [Font Asset Creator](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/FontAssetsCreator.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。

![](media/image130.jpeg)
_TextMesh Pro 字体的 Font 资产设置_

![](media/image131.jpeg)
_Font Asset Creator 窗口_

在此处，你可以指定 Atlas Texture（图集纹理）分辨率、Padding（内边距留白）以及静态字体中包含的字符。如果你只需要特定的 **Character Set**（字符集，例如仅符号或仅字母和数字），这可以优化资源。选择 **Generate Font Atlas** 来烘焙纹理。

- **Dynamic（动态）：** 这不会预先烘焙图集。相反，Dynamic Font 资产从空白图集开始，随着你使用字符自动将其添加进来。

Dynamic Font 资产更加灵活，但在计算上也更为昂贵。它们保持与原始字体文件的链接，该文件必须包含在项目和构建中。

![](media/image132.png)
_源字体和图集可能会增加构建体积：查看包含 ASCII 字符的图集（左图）与包含完整 Unicode 字符集的图集（右图）_

一旦选定了 Static 或 Dynamic Font 资产，其他默认值通常就可以很好地工作。在大多数情况下，你可以保持它们不变。但是，如果你有兴趣进一步优化，请阅读 [Font assets 文档](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/FontAssets.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)以及[这篇 Unity Learn 文章](https://learn.unity.com/tutorial/textmesh-pro-font-asset-creation-and-dynamic-fonts?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)中的其他设置。

> [!TIP]
> **提示：留白与图集分辨率（Tip: Padding and Atlas Resolution）**
>
> **Font Texture** 中的字符之间需要一些留白（Padding，以像素为单位），以便它们能够被单独渲染。Padding 也为 SDF 渐变留出了空间。它越大，过渡越平滑，从而实现高质量渲染以及粗描边等效果。
>
> 如果仅使用 **ASCII** 字符，对于大多数字体而言，分辨率为 512 x 512 且 Padding 为 5 的图集已足够。具有更多字符的字体可能需要更大的分辨率或多个图集。建议将 Padding 大小与 Sampling（采样）大小保持在 1:10 的比例。

## 富文本

[Rich Text](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/RichText.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 通过在文本字段中使用辅助标签来改变文本的外观和排版。你可以在视觉元素（UI Toolkit）或 TextMesh Pro 组件（Unity UI）中使用富文本标签。

此外，**TMP Input** 字段与富文本标签兼容。这使得能够在运行时应用程序中使用它们，例如自定义用户名的外观。

富文本标签可以在不修改文本属性或样式的情况下更改文本的颜色或对齐方式。使用它们可以格式化对话系统中的文本，或者在视觉上强化你想要传达的信息。

前往 **Extra Settings** 可以在 UI Builder 中或 TextMesh Pro 组件内部启用 Rich Text 功能。这样做会恰当地格式化你的文本（包括标签）。例如，位于 **`<b>`** 和闭合 **`</b>`** 标签之间的文本将显示为粗体。

> [!NOTE]
> Unity 2021 LTS 不支持在 UI Toolkit 的 TextField 中使用富文本。

![](media/image133.jpeg)
_在 UI Builder 中启用 Rich Text 标签以使标签修改你的可视文本属性_

查阅这份可用富文本标签和参数的[完整列表](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/RichText.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。

## 文本样式表

如果你的应用程序涉及大量文本，你可能需要考虑创建一个 [Text Style Sheet](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/StyleSheets.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)（文本样式表）来管理其格式。这使你可以集中管理文本的排版规则。

![](media/image134.jpeg)
_可复用的 Text Style Sheet_

考虑 Text Style Sheet 的这些优势：
- 自定义样式可以包含开始和闭合富文本标签，以及前置和后置文本内容。
- 它们提供了一种方便的方法来集中更新文本样式，尤其是与直接更改富文本格式相比。
- 自定义样式可以减少富文本标签的数量。你只需使用一个标签 **`<style=name>`**，它就能应用所有必要的样式。这使得在 Text Style Sheet 中更改一个富文本标签变得更加容易，并且比手动更改多个 **`<style>`** 标签更不易出错。

> [!NOTE]
> 在 TextMesh Pro 中，Text Style Sheets 简称为 [Style Sheets](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/StyleSheets.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。UI Toolkit 对其进行了重命名，以避免与 USS Style Sheets 混淆。

> [!TIP]
> **提示：文本样式设置（Tip: Text styling）**
>
> 在 UI Builder 中应用的文本样式设置仅在 Game 视图中反映更改。在 UI Builder 中进行文本样式更改时，请务必保存并进入 Play 模式以预览效果。

![](media/image135.jpeg)
_在 Unity UI GameObject 的 TextMesh Pro 组件下定位 Style Sheet（上图）。在 UI Toolkit 中，可以在 Panel Settings 资产的 Text settings 下找到它（下图）_

## 字体资产变体

若要进行更改而无需使用全新的 Font Atlas，请通过 **Create > Text Mesh Pro > Font Asset Variant** 创建一个 Font Asset Variant。该变体可以保存字体行度量（line metrics）的备用版本。

该变体存储其自身的 [Face Info](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/FontAssetsProperties.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 设置——例如行高（line height）和下标位置（subscript position）——但仍引用原始 Atlas。因此，它可以拥有与原始 Font 资产不同的独立样式，而无需为纹理消耗额外的空间。

## 精灵资产

你可以通过富文本标签（例如 emoji 表情符号）在文本中包含 Sprite。要使用它们，你需要一个 [Sprite Asset](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.2/manual/Sprites.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)。

导入多个 Sprite 时，请将它们打包进单个图集以减少 Draw Call。确保 Sprite Atlas 具有适合你目标平台的分辨率。有关 Sprite 分辨率的更多信息，请返回[资产准备小节](#资产准备)。

![](media/image136.jpeg)
_Sprite Asset 的常见用例是将 emoji 或图标集成到文本字符串中：图片按顺序展示了导入 Sprite 源文件，接着在 Sprite Editor 中对 Sprite 进行切片，最后在 UI Toolkit 或 TextMesh Pro 中创建 Sprite Asset_

以下是导入 Sprite 用于此目的的常用工作流：
1. 将 **Sprite Atlas** 导入 Unity 并选择 **Sprite Mode: Multiple**
2. 在 **Sprite Editor** 中将图集切片为多个 Sprite
3. 从切片后的文件为 UI Toolkit 或 TextMesh Pro 生成 **Sprite Asset**（选择该文件，然后使用 **Create** 菜单）。
4. 在 Inspector 中，你可以调整 **Face Info** 并自定义此新 Sprite Asset 中每个“字形（glyph）”的外观与名称。此处的任何更改都将替换 Font 资产的默认 **Face Settings**。

> [!NOTE]
> 在此上下文中，**Update Sprite Asset** 将 Sprite Asset 与最新的 Sprite Editor 更改同步。

若要在 Unity UI 中使用此资产，你必须：
1. 选择带有 **TextMesh Pro** 组件的 **GameObject**。
2. 找到 **Extra Settings**

若要在 UI Toolkit 中使用此资产，你必须：
1. 从 **UI Document** 中选择 **Panel Settings**
2. 打开 [Text Settings](https://docs.unity3d.com/Packages/com.unity.ui.builder@1.0/manual/uib-styling-ui-text.html?q=text%20settings?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 资产（如果没有，请创建一个）。
3. 使用 **Text Settings** 文件中的文件浏览器链接到 **Sprite Asset**。

保存并进入 **Play 模式**以使更新后的设置生效。

![](media/image137.jpeg)
_在 UI Toolkit 中利用 Sprite Asset 的设置位置_

使用 Rich Text 标签（**`<sprite index=0>`** 或 **`<sprite name="name">`**）添加 Sprite。嵌入的 Sprite 也会遵循其他文本标签。在[官方文档](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.2/manual/Sprites.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)中查找更多详细信息。

![](media/image138.jpeg)
_使用 [Rich Text 标签](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/RichText.html)在 UI Toolkit 的文本字段中添加 Sprite Asset：确保勾选 Enable Rich Text 复选框（上图）。同样的 Rich Text 标签也可以为 Unity UI Button 中的 TextMesh Pro 文本添加 Sprite（下图）_

## 颜色渐变

在 **TextMesh Pro GameObjects** 中可以使用多达四种颜色的渐变。TextMesh 将顶点颜色（vertex colors）用于其内容，并且渐变是单独应用于每个字符的。

> [!NOTE]
> 颜色渐变目前与 UI Toolkit 尚不兼容（正在开发中）。

---

# 官方示例项目实战剖析与案例研讨

现已在 [Unity Asset Store](https://assetstore.unity.com/packages/essentials/tutorial-projects/ui-toolkit-sample-dragon-crashers-231178?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 上架的 UI Toolkit 示例项目，生动展示了如何在自己的应用程序中充分发挥 UI Toolkit 的强大潜能。

该演示项目由 Unity 团队携手 UI 美术师 Michael Desharnais 倾力打造，它基于 2D 项目《**Dragon Crashers**》（一款在运行时采用最新 UI Toolkit 工作流构建的迷你 RPG）的游戏切片，实现了一套包含前端菜单系统的全功能界面。

若想亲身体验该示例，只需将资源包导入一个全新的 Unity 工程，随后打开主菜单场景（Main Menu Scene），即可展开探索。

位于主界面左侧的常驻导航栏可帮助你在各个模态主菜单界面之间轻松切换：

- **主屏幕（Home screen）**：作为启动应用程序后的主落地页面。你可以使用该界面开始游戏或接收模拟的聊天室消息。

![](media/image139.jpeg)
_主屏幕（Home Screen）作为游戏的主落地界面_

![](media/image140.jpeg)
_角色界面（The character screen）展示了多种 RPG 角色的预览_

- **角色界面（Character screen）**：融合了 GameObject 与 UI 元素。你可以在此探索《**Dragon Crashers**》中的四位不同角色。利用属性（Stats）、技能（Skills）和生平（Bio）选项卡查阅具体角色的详细信息，点击背包槽位（Inventory slots）添加或卸下装备，并使用获取的药水以经典 RPG 方式为角色升级。

- **资源界面（Resources screen）**：提供了指向官方文档、社区论坛以及其他丰富资源的超链接，助你充分发掘 UI Toolkit 的最大价值。

![](media/image141.jpeg)
_从商城界面（The shop screen）购买货币或药水_

- **商城界面（Shop screen）**：模拟了一个游戏内商店，你可以在此购买硬通货与软通货（如黄金或宝石），以及生命药水等虚拟物品。

![](media/image142.jpeg)
_使用邮件界面（The mail screen）查阅模拟电子邮件——你甚至可能赢得奖品！_

- **邮件界面（Mail screen）**：是一个用于阅读虚拟消息的前端界面，它通过带选项卡的菜单将收件箱与已删除邮件清晰分隔。

![](media/image143.jpeg)
_选项栏（The options bar）_

- **选项栏（Options bar）**：位于右上角，用于打开**设置界面（Settings screen）**。你还可以点击黄金与宝石按钮直接跳转至商城对应的选项卡页面。

> [!TIP]
> **关于后端数据的建议**
> 
> 为了专注于 UI 设计与实现本身，该示例项目使用 ScriptableObject 来模拟后端数据（例如应用内购买或邮件消息）。你可以通过 **Resources/GameData** 文件夹自定义这些占位替身数据。
> 
> ![](media/image144.jpeg)
> _Resources 文件夹存放 ScriptableObject 数据_
> 
> 请牢记：在 UI Toolkit 中，UI 布局与样式是与代码彻底解耦的。修改或重构后端数据完全独立于 UI 设计本身进行。即便你的开发团队在后续替换了底层的后端系统，上层 UI 界面依然能够正常运转。

---

## 左侧常驻导航栏

左侧这一列纵向排布的按钮提供了进入构成主菜单的五个模态界面的入口。在各个界面之间切换时，这些按钮始终保持激活状态，按钮上的动画标记与样式过渡则清晰指示出当前正处于活动状态的界面。

![](media/image145.jpeg)
_左侧常驻导航栏（The menu bar）_

在导航栏的左上角，配有一个独立的 **Level Meter**（等级计量器）组件，它使用 **Radial Counter**（径向计数器，详见下文的[自定义 UI 控件小节](#自定义-ui-控件)）显示玩家当前的等级。Render Texture 则充当了角色头像的替身，使你能够在屏幕上无缝呈现带有动画或其他特效的传统 GameObject。

## 主屏幕

这一标题主界面宣告了游戏的开始，并包含若干特定的 UI 元素。第一个是启动游戏场景的 **Play Level**（开始关卡）按钮；第二个是位于屏幕底部的**聊天（Chat）**窗口，用于模拟显示来自聊天室的玩家消息。

## 角色界面

与此同时，角色界面融合了 GameObject 与 UI 元素。角色预览区域在平铺背景之上展示了一个带有 2D 光照和骨骼绑定的动态角色。

![](media/image146.jpeg)
_GameObjects 构成了背景_

通过添加 UI Toolkit 元素，角色界面变得更加生动饱满。

![](media/image147.jpeg)
_添加了 UI Toolkit 界面后（UI Toolkit interface added）_

让我们来逐一了解 UI Toolkit 角色界面中的一些核心要素：

- 界面可以预览来自 **Resources/GameData** 的四位不同角色，点击左右箭头按钮即可在不同角色之间来回轮换。
- 四个装备槽位环绕在角色预览窗口周围。点击空槽位将打开**背包界面（Inventory screen）**（下文将作详细介绍），你可以在其中选择特定的装备道具。**Auto-equip**（自动装备）按钮会自动从可用装备池中挑选最优装备填入槽位；**Unequip**（全部卸下）按钮则会一键清空所有四个槽位。
- 屏幕底部的一个文本标签显示了角色升级所需的局内能力药水数量。**Level up**（升级）按钮采用了一个动态 Render Texture 来指示其可用状态（不可用时则自动置灰）。
- 右侧的属性面板是一个选项卡式菜单，囊括了每个角色的核心属性数据。此处通过一个 MonoBehaviour 驱动一组视觉元素，根据当前选中的选项卡动态隐藏或显示对应内容（详见下文的[自定义 UI 控件小节](#自定义-ui-控件)）。各个选项卡分别展示了属性（基础攻击力与防御力）、技能（特殊能力）以及生平传记（文本背景故事）。尽管这些数值在演示 Demo 中并不会实际影响游戏玩法，但该 UI 淋漓尽致地展现了在类似商业级 RPG 界面中组织与呈现复杂数据的绝佳范式。

## 背包界面

在角色界面中点击任意一个装备槽位，都会呼出一个专门的背包界面。该 UI 的行为类似于一层全屏遮罩覆盖层（Overlay），使其成为当前屏幕上唯一处于活动状态的窗口。这一效果是通过在背景中放置一个全屏的大尺寸 VisualElement 实现的。

通过将其 Picking Mode 设置为 **Position**，它能够拦截并阻止指针事件穿透传递至界面下方的其他区域。当你关闭背包界面时，所选装备将自动保存至角色的数据中。

![](media/image148.jpeg)
_背包界面的层级结构（The inventory screen structure）_

![](media/image149.jpeg)
_填充了 ScriptableObject 数据的背包（The inventory, populated with ScriptableObject data）_

背包面板由多行空槽位构成。一个后台脚本会检索 **Resources/GameData/Equipment** 文件夹中的特定 ScriptableObject 资产，随后自动填充对应的装备图标。

下拉列表（Drop-down）控件允许玩家按**稀有度（Rarity）**（普通、稀有等）以及**装备类型（Gear Type）**（如武器或头盔）对道具进行筛选过滤。这些控件通过自定义编写的 C# 逻辑代码来应用对应的筛选规则。

## 商城界面

商城界面使用另一个选项卡菜单展示三个不同类型的商店分类，分别对应其产品类别（黄金、宝石或药水）。每个商品项都是一个独立的 [VisualTreeAsset](https://docs.unity3d.com/ScriptReference/UIElements.VisualTreeAsset.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)，UI Toolkit 会在运行时针对 Resources/GameData 中的每一个 ScriptableObject 动态实例化一个商品项。

![](media/image150.jpeg)
_商城界面（The shop screen）_

当同屏商品数量过多时，自定义样式的 ScrollView 支持水平横向平滑滑动。打折促销卡片经过特殊放大处理，并拥有专属的样式与独特装饰元素。**Shop Item（商品项）**组件内置了自身的初始化逻辑，用于动态显示或隐藏对应的图标与折扣标签。

## 邮件界面

邮件界面展示了一个局内消息通信系统的微型前端。选项卡菜单将收件箱与已删除邮件箱清晰隔离。

![](media/image151.jpeg)
_模拟的邮件界面（A simulated mail screen）_

名为 **Mail Item** 的 VisualTreeAsset 模板代表了每一封具体的消息邮件。每个邮件项中的文本内容反过来对应来自 Resources/GameData 的 ScriptableObject 数据。邮件的未读或已删除状态决定了其在界面中的呈现样式。部分邮件还附带奖励或奖品，其领取形式与商城界面中的免费道具类似。

> [!TIP]
> **关于自定义光标的建议**
> 
> 借助自定义光标为你的 UI 增添更多视觉风采！使用 Cursor 属性可以用指定的纹理替换屏幕上的默认鼠标指针。当鼠标悬停在界面的特定区域之上时，指针便会自动发生形态改变。
> 
> 示例项目中包含了 **Cursor A** 与 **Cursor B** 两组图像，用于直观区分非交互式元素与可交互控件。你可以在 UI Builder 的 Inspector 中，直接将 Cursor 属性赋予指定的 Name（名称）、Class（类名）或 Type（类型）选择器。
> 
> ![](media/image152.jpeg)
_在 UI Builder 中指定自定义光标（Assign cursors in the UI Builder）_


## 设置界面

设置界面允许用户切换 UI 主题、重置部分演示计数器以及调节游戏音量。其中的各个 UI 控件直接映射到 **Game Data Manager** 中的数值字段，该管理器负责持久化保存数据以便复用。尽管在演示 Demo 中并非所有字段都具备实际生效的功能，但设置界面生动展现了标准视觉元素与游戏底层数据连接打通的标准范式。

![](media/image153.jpeg)
_设置界面用于修改 Game Data Manager 的数值_

> [!TIP]
> **关于 Game Data Manager 的建议**
> 
> 出于演示目的，你也可以在运行时直接修改 Game Data Manager 中的各项参数。当应用程序退出时，这些修改后的数值会自动持久化保存。

## 主菜单

在主菜单中，你可以深入观察如何将现有的 **UI Document**（UXML）作为模板嵌套复用在另一个 UI Document 之中。例如，主屏幕、商城界面以及邮件界面，在主菜单 UI Document 中全部都是作为模板实例（Template Instances）引入的。UI 的每个子文档在项目工程中都拥有自己独立的 **UXML 资产**文件，这与 Unity 中 Prefab（预制体）的工作机制非常类似。

主菜单 UI Document 生动展示了如何将一个庞大复杂的整体界面拆解为若干细小模块。这样做可以使开发人员独立制作和维护各个子文档，随后再将其统一装配整合至一个总 UI Document 之中。或者，你也可以在同一个 GameObject 上挂载多个 UI Document 组件，分别独立引用不同的 UXML 资产。

![](media/image154.jpeg)
_主菜单（The main menu）_

> [!TIP]
> **将 UXML 作为模板复用的操作指南**
> 
> 按照以下步骤将一个 UI Document 用作嵌套模板：
> 1. 在 **Library > Project** 选项卡下，找到你希望实例化的目标 UXML 资产。
> 2. 将其直接拖拽到 Hierarchy（层级树）中，操作方式与从 Library 拖拽普通内置控件完全一致。
> 
> 模板实例会以名为 [TemplateContainer](https://docs.unity3d.com/ScriptReference/UIElements.TemplateContainer.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 的特殊视觉元素形式出现在 Hierarchy 中，其 UXML 文件名称会以灰色文本显示。若要对此层级结构进行修改，必须直接编辑原始的源 UI Document 文件。
> 
> 右键点击该模板容器呼出的上下文菜单提供了以下快捷选项：
> - **Open in UI Builder**（在 UI Builder 中打开）：关闭当前的 UI Document 并直接打开该实例化的目标 UI Document。
> - **Open Instance in Isolation**（在隔离模式下打开实例）：将当前的 UI Document 保持在后台，并在前台单独加载被实例化的 UI Document。
> - **Open Instance in Context**（在上下文环境中打开实例）：将当前的 UI Document 置为只读且置灰的衬底状态，同时在前台加载被实例化的 UI Document 以便参照上下文进行编辑。
> 
> 就像使用 Prefab 一样，对模板 UXML 源文件所做的任何修改都会自动同步传递至其所有引用实例中。你还可以通过右键上下文菜单（**Right-click > Create Template**），直接将当前 Hierarchy 中的某一部分现有层级就地转换为 Template Container。
> 
> 查阅官方文档[《将 UXML 实例作为模板使用》（Using UXML instances as templates）](https://docs.unity3d.com/Manual/UIB-structuring-ui-templates.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)获取更多进阶细节。

## 游戏实机界面

游戏场景呈现了《Dragon Crashers》项目的一个精简版迷你实机切片。游戏全程自动进行，英雄们出场挥剑迎战敌方巨龙。

![](media/image155.jpeg)
_游戏实机界面（The game screen）_

相较于最初的旧版演示 Demo，游戏实机界面的交互链路经过了全面重构，新版在以下几处核心系统中有针对性地采用了 UI Toolkit：

- 位于右上角的 Pause（暂停）按钮可打开独立的暂停大屏。
- 当英雄受到巨龙攻击掉血时，你可以将治疗药水拖拽至受伤的角色身上为其施加治疗补血。
- 带有法力值（Mana）进度条的角色卡片在屏幕底部整齐排布。
- 自定义生命值血条（Health bar）分别悬浮在每位角色的头顶屏幕位置以及敌方 Boss 巨龙的正下方。
- 当达成对应的胜利或失败条件时，将触发弹出胜利（Victory）或失败（Defeat）模态大屏。

![](media/image156.jpeg)
_胜利与失败界面（The Victory and Defeat screens）_

## 参考图

如果你为 UI 设计准备了详尽的原型效果图（Mockups），在 UI Builder 中搭建界面时可以将它们作为基准参考底图。在 Hierarchy 中选中 **UXML** 根对象，务必确保其 **Canvas Size**（画布尺寸）与你的美术设计稿分辨率保持严格一致——否则图像会发生失真变形或拉伸压扁。

Michael Desharnais 制作的原始设计原型图全部收录在工程的 **Assets/Reference** 文件夹中。仔细比对它们能够帮助你深入理解从最初视觉设计到最终工程落地实现的完整推演历程。

> [!TIP]
> **关于主题设计参考的建议**
> 
> 细心观察主屏幕与设置界面中丰富多样的节日主题装饰元素。只需点缀少量精心布置的装饰性控件，就能为你的 UI 带来洋溢的节日氛围与鲜明的视觉特色。
> 
> ![](media/image157.jpeg)
> _主题参考图（Theme reference）_

若想将设计参考稿作为 UI Builder 的画布底图，只需将该图像作为 **Texture 2D** 文件导入工程。高清参考原图即可直接充当排版布局的描摹样板。

![](media/image158.jpeg)
_参考图像作为画布背景（Reference image as a Canvas background）_

此外，如果你希望将参考原稿作为半透明覆盖层（Overlay）叠加在界面之上进行像素级比对，也可以借助全屏视觉元素来实现。具体操作步骤如下：

1. 创建一个独立的 **UI Document** 对象，并赋予其较高的 **Sort Order**（排序层级）。
2. 在其 **Visual Tree** 中添加一个或多个元素，将其宽度与高度拉伸填满 Game 视图的整个宽高。将这些元素的背景图切换为你的美术参考原稿。
3. 在 UI Builder 中预先设定理想的 **Opacity**（不透明度），或者编写一个简单的自定义 **MonoBehaviour** 脚本在运行时进行动态交互式调节。示例项目中包含了一个名为 `ReferenceScreen.cs` 的脚本，专门用于在运行时动态修改根元素的 Opacity 属性。
4. 务必确保该覆盖元素的 **Picking Mode** 设置为 **Ignore**（忽略），以免遮挡射线并干扰正常界面的鼠标交互。
5. 将参考图用作背景底图或半透明覆盖层，能够极大地辅助你还原设计稿的原始比例与空间排布。在调试时上下拖拽 Opacity 滑块，即可精准校验每个视觉元素的像素级对齐情况。

![](media/image159.jpeg)
_参考原画作为背景或覆盖层（Reference art as a background or overlay）_

## 自定义 UI 控件

UI Toolkit 内置了规模庞大、开箱即用的标准容器（Containers）与控件（Controls）类库。只要配合恰到好处的样式修饰，它们几乎能够满足绝大部分常规 UI 开发诉求。

然而，优秀的设计师往往擅长跳出常规思维的框架。正因如此，UI Toolkit 赋予了开发者对标准库控件进行深度定制甚至随心所欲扩展派生的强大自由度。

本示例项目集中展示了若干精心打造的自定义控件，供广大开发者汲取灵感：

- **选项卡菜单（Tabbed menus）**：支持根据当前选中的选项卡动态呈现或隐藏特定内容。顶部选项卡中的每个元素都会监听 `PointerClickEvent` 事件，随后在下方的内容面板区域显示对应的子元素。选项卡菜单因而能够在同一块寸土寸金的屏幕空间内复用呈现大量额外信息（角色界面右侧的属性窗口就是极具代表性的绝佳范例）。
查阅官方教程[《构建面向运行时的选项卡菜单》（Create a tabbed menu for runtime）](https://docs.unity3d.com/Manual/UIE-create-tabbed-menu-for-runtime.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)了解如何一步步搭建该自定义控件。

![](media/image160.jpeg)
_CharStatsPanel.uxml 展示了属性、技能与生平的选项卡_

- **滑动开关（Slide toggle）**：这一自定义视觉元素用于表示布尔值（true 或 false）。用户可以通过鼠标点击、键盘输入或手柄摇杆来回拨动开关，带给玩家完全不同于标准库普通 Toggle 勾选框的操作质感。
查阅官方教程[《创建滑动开关自定义控件》（Create a slide toggle custom control）](https://docs.unity3d.com/Manual/UIE-slide-toggle.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)了解如何编写这一自定义控件。

![](media/image161.jpeg)
_滑动开关（slide toggle）是标准布尔 Toggle 的替代方案_

- **径向计数器（Radial Counter）**：这是一款圆环形状的自定义进度条控件，用于直观展示 0 至 100 之间的数值。它在跟踪百分比进度方面非常便捷实用。在示例项目中，它用于呈现玩家的综合总等级（涵盖经验值、奖杯数等）。当普通的条形水平进度条无法满足表现欲时，不妨使用它来增强视觉重点。
查阅官方教程[《创建径向进度指示器》（Create a radial progress indicator）](https://docs.unity3d.com/Manual/UIE-radial-progress.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)了解该自定义控件的具体实现。

![](media/image162.jpeg)
_径向计数器（The Radial Counter）_

> [!NOTE]
> 项目中的部分代码示例可以通过添加简单的 MonoBehaviour 组件来完成；而另一些高级控件则派生并定义了全新的 VisualElement 类，拥有自身独特的定制属性与事件行为。

## USS 过渡动画

为菜单界面增添细腻的过渡动效能够带来极佳的视觉润色与工业品质。借助 Inspector 中的 [Transition Animations](https://docs.unity3d.com/Manual/UIE-Transitions.html) 属性，UI Toolkit 使这一制作流程变得非常轻松便捷。

正如[前文所述](#过渡动画)，你可以自由调节 Property（目标属性）、Duration（过渡时长）、Easing（缓动函数）以及 Delay（延迟时间）来编排动效。配置完成后，只需在代码中改变样式，UI Toolkit 就会在运行时自动执行平滑的过渡补间动画。

![](media/image163.jpeg)
_为元素的不同状态配置专属的选择器_

![](media/image164.jpeg)
_为每个选择器状态添加过渡动画；随后 Unity 将自动应用动画_

对于 Button 按钮元素而言，实现这类过渡动画甚至不需要编写任何额外代码，因为伪类（如 `:active`、`:inactive`、`:hover` 等）都可以拥有专属于自己的选择器规则。一旦样式状态发生切换，补间过渡就会全自动触发。你的按钮仅凭标准 UI 事件即可实现放大、缩小或淡入淡出。

对于其他常规元素，你则需要调用 UI Element API 中的 `RemoveFromClassList` 与 `AddToClassList` 方法来动态切换样式类。你可以在导航栏的 `HighlightElement` 逻辑方法中查阅到该技术的具体实现代码。

在 **MenuBar.uxml** 中，我们为 **Opacity**（不透明度）与 **Scale**（缩放比例）配置了过渡动画。当底层脚本在 `.menu__label` 与 `.menu__label--active` 选择器之间来回切换时，按钮图标与文字标签就会随着 `PointerClickEvent` 点击事件的发生，平滑舒展地播放过渡动画。

![](media/image165.jpeg)
_导航栏按钮与图标响应 PointerClickEvent 触发动画_

> [!TIP]
> **进阶探索：超越本书范畴**
> 
> 全面逐行剖析演示项目的所有底层源代码超出了本书的范畴，但开发者若想深入领会这些高水准界面的工程化落地方案，非常推荐亲自研读工程中的源码实现。
> 
> 项目中的绝大多数游戏内界面均遵循高度一致的标准设计范式。整体架构大体推崇源自 MVC 模式家族的 [Model View Presenter](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93presenter)（MVP）经典架构模式。该模式将每个界面清晰划分为三个组成部分，分别对应数据（Data）、用户界面（UI）与中介业务逻辑（Logic）。例如，主屏幕（Home screen）具体由以下部分构成：
> 
> - 作为 ScriptableObject 存在的**关卡数据（Level Data）**或**聊天数据（Chat Data）**
> - 通过 USS 与 UXML 文件专门调度与操纵界面呈现的 `HomeScreen.cs` 脚本
> - 负责处理非 UI 游戏逻辑并在底层数据与上层 UI 之间充当双向中介沟通协调者的 `HomeScreenController.cs` 脚本
> 
> 这仅仅展示了在实际项目中使用 UI Toolkit 的其中一种架构典范。欢迎亲自下载并自由探究项目源码以获取更多架构灵感。
> 
> 如果你对该官方示例项目有任何疑问或心得体会，欢迎前往[该论坛专帖](https://forum.unity.com/threads/the-ui-toolkit-sample-project-dragon-crashers-is-now-available-on-the-asset-store.1332075/)交流讨论。若有针对 UI Toolkit 系统的通用反馈与建议，请移步[官方 UI Toolkit 专版论坛](https://forum.unity.com/forums/ui-toolkit.178/)。
> 
> **编辑器扩展 UI（Editor UIs）**
> 
> 前文探讨的重点主要集中在面向运行时的 Runtime UI，但事实上，UI Toolkit 在打造 Unity 编辑器扩展 UI（Editor UIs）方面同样表现惊艳。借助编辑器扩展，你可以为团队定制高度专属的开发工具链，从而成倍提升游戏生产研发管线的整体效率。无论是打造定制化的关卡设计工作流、实现繁琐日常任务的批处理自动化，还是程序化生成游戏数据，UI Toolkit 都能游刃有余。
> 
> 查阅官方[说明文档](https://docs.unity3d.com/Manual/UIToolkits.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)了解创建自定义 Editor 窗口的详尽技术规范，亦可访问 [Unity Asset Store 工具与扩展专区](https://assetstore.unity.com/tools?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)探索海量现成工业级 UI 插件与工具链案例。

---

# UI Toolkit 未来展望与官方资源指南

在 2022 年，UI Toolkit 团队的重心是将 UI Toolkit 打造成适用于制作编辑器扩展 UI（Editor UI）的生产就绪（Production-ready）方案。也就是说，在开发 Unity 编辑器扩展方面，它现已成为全面取代 IMGUI 的官方首选推荐方案。

在 2023 年，团队将推进更多底层的根基性改进，以在构建 UI 时同步提升开发效率与可扩展性。这些改进将包含对设计师更加友好的数据绑定（Data-binding）工作流（即用于将数据绑定至 UI 的可视化工作流）。

你可以随时访问我们的游戏玩法与 UI 设计技术[路线图（Roadmap）页面](https://unity.com/roadmap/unity-platform/gameplay?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)，了解有关 UI Toolkit 未来规划的更多最新资讯。

## 游戏咨询与专业培训

Unity 专业培训（Unity Professional Training）为你赋予在 Unity 中更具生产力地开展工作与高效协同所需的专业技能与深厚知识。我们提供针对各行各业专业人士、覆盖各个技能层次、支持多种交付形式的丰富培训课程目录。

所有培训教材均由经验丰富的教学设计师携手我们的工程师与产品团队联合打造。这意味着你始终能够接受针对最新 Unity 技术的与时俱进的前沿培训。

[了解更多](https://unity.com/learn/professionals?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)关于 Unity 专业培训如何全方位支持你及你的团队。

## 更多官方进阶资源

- 获取更多免费进阶内容的 [Unity 最佳实践（Unity best practices）](https://unity.com/how-to?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook)
- [Unity UI](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/index.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 与 [UI Toolkit](https://docs.unity3d.com/Manual/UIElements.html?utm_source=demand-gen&utm_medium=pdf&utm_campaign=authoring-optimizing-ui&utm_content=ui-design-ebook) 官方文档
- Unity Learn 上的 [UI 教程（UI tutorials）](https://learn.unity.com/search?k=%5B%22tag%3A5818e455090915002eeb1b8a%22%5D)

---

# 经典商业案例研讨：《Timberborn》（木匠朋克）与 UI Toolkit 迁移之旅

![](media/image166.jpeg)

![](media/image167.jpeg)
_由 [Mechanistry](https://mechanistry.com/) 研发并发行的《Timberborn》实机画面，现已在 Steam 平台面向 PC 与 Mac 开启抢先体验（Early Access）_

一套具备高可扩展性、极佳灵活性与卓越性能，且贯穿全游戏始终保持元素高度一致的用户界面系统——这正是 Mechanistry 团队为其全新力作《Timberborn》的 UI 系统设立的核心诉求。

由直立行走的海狸为主体的城市与殖民地建设模拟游戏此前算不上一个成熟的既定流派，但在《Timberborn》正式发售后这一现状或许将彻底改写。游戏设定在一个末日后的世界中，玩家可以从不同阵营的勤劳海狸中做出选择，每个阵营都具备独特的建筑风格与玩法特色。这些高度进化的海狸通过水坝和炸药来驾驭河流，利用木材和金属建造错落有致的垂直定居点，并通过灌溉土地在致命的干旱中顽强求生。

游戏设计师 Bartłomiej Dawidów 与程序员 Paweł Duda 深刻意识到，在向玩家呈现《Timberborn》中交织交错的复杂系统、庞大资源网络与精密科技树时，用户界面扮演着举足轻重的决定性角色。早在 2018 年该作启动早期内部试玩时，UI Toolkit 尚未推出面向运行时的功能支持，因此团队最初选择了基于传统的 Unity UI（uGUI）起步构建。

## 从 Unity UI 全面迁移至 UI Toolkit

随着 UI Toolkit 不断引入更多全新功能与强大特性，两位主创认为彻底迁移 UI 系统的时机已经成熟。这项浩大的工程涵盖了多个渐进阶段：

1. **清理 UI 代码架构**：使其具备模块化与高灵活性，消除代码坏味道（Code smells），并对所有 UI 关联的代码进行全面梳理优化。
2. **在 UI Toolkit 中重制所有 UI 元素**：在全新架构下完整重建整套界面控件。
3. **重新设计资产以获得更出众的视觉呈现**：大幅提升美术资产的审美品质。

迁移工作始于 2021 年 1 月，历时近 9 个月，三个阶段耗时大致均分。过程中虽历经波折（例如团队决定将最终的视觉重新设计阶段顺延至抢先体验发布之后），但最终一切进展顺利，全新的 UI 系统赶在游戏 9 月份发布前夕按时交付。

![](media/image168.jpeg)
_处于当前开发状态下的《Timberborn》_

Unity UI 固然是已被众多游戏反复验证的成熟解决方案，但特别是在 UI 需要不断扩展并在各种复杂菜单和屏幕之间保持严格一致性的项目中，UI Toolkit 提供了多项关键优势，Bartłomiej 和 Paweł 着重指出了以下几点：

- **响应式布局（Responsive layouts）**：在《Timberborn》中，海量 UI 面板在外观上都如同密密麻麻的电子表格（Spreadsheets），因此要让所有数据行列整齐对齐是一项极其繁重的体力活（更不用说过去稍有改动就可能导致整个面板排版崩溃）。
- **随心移动元素、复用组件与创建模板（Moving elements around, reusing them, and creating templates）**：在 UI Toolkit 中，诸如增设覆盖样式等任务变得异常轻巧，无需编写过多冗余代码。
- **借助 UXML 和 USS 文件实现简单直观的版本控制（Version control is straightforward with UXML and USS files）**：由于这些文件是纯文本的人类可读文件，版本差异在 Git 中清晰可见，这极大地方便了分支合并与冲突解决。此外，能够直接在喜爱的代码编辑器（IDE）中编写构建 UI 也是一种非常惬意且高效的转变。

## 代码编写与 UI Builder 协同并进

UI Toolkit 带给团队的另一大核心收益在于 UI Builder 可视化编辑器。用主创们的话来说，在项目迁移的初期阶段，UI Builder 在理解组件底层行为、极速搭建原型以及构建自定义控件方面起到了“巨大的帮助”。

尽管他们通常更倾向于通过纯 C# 代码直接创建 UI，但团队依然会使用 UI Builder 来即时查看视觉变动（特别是那些基于模板组合而成的界面），验证层级树结构并获取极速的直观反馈（主要用于新建 UXML 文件的早期构思阶段）。在界面即将完工时，他们也会借助它通过手动调整 USS 样式来对各项数值进行微调（游戏中绝大多数样式规则均定义在 USS 文件中）。

![](media/image169.jpeg)
_《Timberborn》中的 UI 示例_

![](media/image170.jpeg)
_《Timberborn》采用通用渲染管线（URP），让玩家能够建造画面表现丰富的海狸城市_

我们期待在未来分享更多关于 Mechanistry 团队深度运用 UI Toolkit 的幕后研发心得。在此期间，欢迎前往 [Timberborn.com](http://www.timberborn.com) 体验该作在 PC 与 Mac 平台的抢先体验（Early Access）版本。
