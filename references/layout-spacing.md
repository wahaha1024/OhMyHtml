# Layout & spacing baseline — 六大设计系统对照与 OhMyHtml 基线

来源：用户 2026-12-27 转发 @jackluos3lpo 的 X 帖所列 6 家官方设计文档，逐页查证后整理。
数值标注：**[实查]** = 本次直接读到官方页面原文；**[Camoucat 实查 2026-12-27]** = 用 Camoucat profile2 + 东京 SOCKS 代理在真实浏览器里读到官方页原文/原图；**[搜索补]** = 官方页无此数值或抓取失败，经搜索摘要交叉核对（多源一致才收）；**[未查到]** = 已试 Camoucat 仍没查到，不编造。

## 优先级（先读这条）

布局/间距取值冲突时按此顺序，靠前者赢：

1. **用户的话**（当次明确要求）
2. **样式 token**（`styles/` 里所选样式自带的间距/容器/密度规定）
3. **本基线**（样式没规定的地方，用这里的阶梯和默认值）
4. **生成器默认**（answer-me-with-html / visual-explainer 的自带排版）

本文件不是新样式，不进样式计数；它只补样式文件通常不写全的那层：间距阶梯、栅格、断点、触控目标、内容宽度。

## 六家对照

| 维度 | Apple HIG | Google Material 3 | Microsoft Fluent 2 | IBM Carbon | Atlassian | Ant Design |
|---|---|---|---|---|---|---|
| 官方页 | developer.apple.com/design/human-interface-guidelines/layout | m3.material.io/foundations/layout/canonical-examples/overview | fluent2.microsoft.design/layout | carbondesignsystem.com/building-blocks/foundations/spacing/overview | atlassian.design/foundations/spacing/ | ant.design/docs/spec/layout/ |
| 基数 | 无官方间距阶梯（HIG layout 页只讲 safe area + 系统 layout margins/guides，不给 iOS 数值）**[Camoucat 实查 2026-12-27]**；8pt 步进+4pt 半步是通行约定 **[搜索补]** | 8dp（space100=8dp，主单位为 8 的倍数，2/4/6/10 为嵌套单位）**[Camoucat 实查 2026-12-27]** | 4px **[实查]** | 2/4/8 倍数（2x Grid）**[实查]** | 8px（`space.100`=8px）**[实查]** | 8 **[实查]** |
| 间距阶梯 | 约定 4,8,12,16,20,24,32… **[搜索补]** | system token 0,2,4,6,8,10,12,14,16,20,24,32,36,40,48,56,64,72dp **[Camoucat 实查 2026-12-27]** | 0,2,4,6,8,10,12,16,20,24,28,32,36,40,48,52,56（2/6/10 为图标光学修正）**[实查]** | 2,4,8,12,16,24,32,40,48,64,80,96,160 **[实查]** | 0,2,4,6,8,12,16,20,24,32,40,48,64,80 **[实查]** | 常用尺寸两数组（原图实读）：蓝 4,16,24,40,64,104,168,272,440,720,1152,1920；红 8,12,20,32,48,80,128,208,336,552,896,1440 **[Camoucat 实查 2026-12-27]**（注：含 4/12/20，并非全是 8 的倍数，正文说法与图不完全一致）；栅格间隔推荐 (16+8n)px **[搜索补]** |
| 栅格 | 无栏栅格，靠 safe area + layout guides；tvOS 网格横向间距 40pt、纵向最小 100pt **[Camoucat 实查 2026-12-27]** | M3 官方 grids 页不给栏数，改用 pane + rulers **[Camoucat 实查 2026-12-27]**；4/8/12 栏是 M2 旧说法 **[搜索补]** | 12 栏（可分 2/3/4/6）**[实查]** | 4/8/16 栏随断点 **[Camoucat 实查 2026-12-27]** | 2 栏（xxs）/6 栏（xs、s）/12 栏（m 起）**[Camoucat 实查 2026-12-27]** | 24 栅格 **[实查]** |
| 槽宽 gutter | — | pane 间 spacer 24dp（medium 起）**[Camoucat 实查 2026-12-27]**；栏槽宽官方未给，8/12/16/24 的说法均为 M2/第三方，不采 | 基数倍数，随断点变（无固定值）**[实查]** | 总槽宽 32px（每栏 padding 16px 恒定）**[Camoucat 实查 2026-12-27]**；narrow 16 / condensed 2 **[搜索补]** | 12px（xxs–s）/16px（m 起）**[Camoucat 实查 2026-12-27]** | 固定不随浏览器缩放，推荐 (16+8n)px **[实查+搜索补]** |
| 页边距 margin | HIG layout 页未给 iOS 数值（只说遵循系统 margins）；tvOS 上下 60pt、左右 80pt **[Camoucat 实查 2026-12-27]**；compact 16pt / regular 20pt 是 UIKit 默认值通行说法 **[搜索补]** | compact 16dp / medium、expanded、large、extra-large 均 24dp **[Camoucat 实查 2026-12-27]** | 固定或百分比，随断点变 **[实查]** | 0（320）/16（672–1312）/24（1584）**[Camoucat 实查 2026-12-27]** | 16px（xxs–s）/32px（m 起）**[Camoucat 实查 2026-12-27]** | 上下布局：两侧留白设最小值，超限后中间内容区动态缩放 **[实查]** |
| 断点 | size class（compact/regular），按可用空间而非设备/方向 **[Camoucat 实查 2026-12-27]** | <600 / 600–839 / 840–1199 / 1200–1599 / 1600+ dp **[实查]** | 320–479 / 480–639 / 640–1023 / 1024–1365 / 1366–1919 / 1920+ **[实查]** | 320 / 672 / 1056 / 1312 / 1584 **[Camoucat 实查 2026-12-27]** | xxs 320–479 / xs 480–767 / s 768–1023 / m 1024–1439 / l 1440–1767 / xl 1768+ **[Camoucat 实查 2026-12-27]** | 设计画板统一 1440；主流屏 1920/1440/1366/1280 **[实查]**；组件断点数值本页未给（已用 Camoucat 试过）**[未查到]** |
| 内容最大宽 | 未查到（layout/accessibility 两页已用 Camoucat 试过） | 正文行长 40–60 字符 **[实查]**；fixed pane 默认宽 expanded 360dp / large·extra-large 412dp（side sheet 上限 400dp）**[Camoucat 实查 2026-12-27]**；body 宽 840/1040 仅见第三方 **[搜索补，不采为官方]** | 未查到（layout 页已用 Camoucat 复查） | max 断点 1584px **[Camoucat 实查 2026-12-27]** | fixed-wide 1296px / fixed-narrow 864px（含边距）；fluid 无上限 **[Camoucat 实查 2026-12-27]** | 示例：1440 上下布局内容区 1168 **[实查]** |
| 触控目标 | 默认控件尺寸 iOS/iPadOS/watchOS 44×44pt（最小 28×28）、macOS 28×28（最小 20×20）、tvOS 66×66（最小 56×56）、visionOS 60×60（最小 28×28）；控件周围 padding 有边框约 12pt、无边框约 24pt（HIG accessibility 页）**[Camoucat 实查 2026-12-27]** | ≥48×48dp（density 页：accessible target 保留最小 48×48dp）**[Camoucat 实查 2026-12-27]** | iOS/Web 44×44、Android 48×48 **[实查]** | 交互图标触控目标 ≥44px（示例 22px 图标居中于 48px 目标，icons guidelines 页）**[Camoucat 实查 2026-12-27]** | pressable 区域最小 24×24px（WCAG Target Size Minimum AA）**[Camoucat 实查 2026-12-27]** | 未查到官方数值（layout 页及搜索均无 Ant 自有规定，已用 Camoucat 试过）**[未查到]** |
| 密度分级 | — | pane 数随断点 1→2→3；medium 双 pane 仅限低密度内容 **[实查]** | 组件内小间距 / pattern 中 / layout 大，三层 **[实查]** | 小增量管细节、大增量管密度；断点处可跳阶（如 1440 用 spacing-05、768 用 spacing-03）**[实查]** | 三档：0–8 紧凑小件 / 12–24 较大组件 / 32–80 布局级 **[实查]** | 左右布局固定左导航+右工作区动态缩放 **[实查]** |
| 经典布局型 | safe area 内排布 **[Camoucat 实查 2026-12-27]** | feed / list-detail / supporting pane（主区约 2/3）**[实查]** | column / manuscript（单栏保行长）/ modular / baseline grid **[实查]** | 2x grid fluid/fixed/hybrid 栅格 **[Camoucat 实查 2026-12-27]** | fixed-wide / fixed-narrow / fluid **[Camoucat 实查 2026-12-27]** | 左右布局 / 上下布局 **[实查]** |

## 共识提炼（六家一致或多数一致）

1. **间距只从有限阶梯取**，不随手写任意 px。Carbon 明说偏离阶梯应尽量避免 **[实查]**；Fluent/Atlassian 把阶梯做成 token **[实查]**。阶梯的公共子集高度重合：**2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80**（Carbon 与 Atlassian 几乎同表，Fluent 更细，Ant 只取 8 的倍数）。
2. **亲密性**：距离即关系——近 = 相关、远 = 无关；同间距 = 同权重；用留白分组，优先于画线分隔。Fluent、Carbon、Atlassian 三家原文同义 **[实查]**。
3. **留白即层级**：周围空间越大的元素越重要；整页不能处处密，要有让眼睛休息的白。Fluent、Carbon **[实查]**；Atlassian 用留白排重要性 **[实查]**。
4. **小屏边距 16、大屏 24**：Material 16/24dp、Carbon 0/16/24px、Atlassian 16/32px **[Camoucat 实查 2026-12-27]**；Apple 16/20pt 为 UIKit 默认值通行说法，HIG 未给数值 **[搜索补]**。
5. **触控目标 44 起步**：Apple 默认 44pt、Carbon ≥44px、Fluent iOS/Web 44 / Android 48、Material ≥48dp **[实查+Camoucat 实查 2026-12-27]**；Atlassian 只守 WCAG AA 下限 24px。图标可以小，命中区不能小（扩 padding，不放大图形）。
6. **断点按窗口宽分档、档内流体**，不按设备型号设计。Material 明说 **[实查]**；各家断点数值不同，但「<600 单栏、600–840 过渡、840+ 多栏、1200+ 桌面、1600 封顶」是 Material 与 Fluent/Carbon 大致对齐的骨架。
7. **正文行长受控**：Material 40–60 字符/行 **[实查]**；Fluent manuscript grid 单栏保行长 **[实查]**。宽屏加 pane/栏，不拉长正文行。
8. **光学修正允许、但仍从阶梯取**：Atlassian 明说视觉重量不平衡时用阶梯单位微调 **[实查]**；Fluent 的 2/6/10 是为图标对齐 4px 网格的官方例外 **[实查]**。

## OhMyHtml 通用基线（样式没规定时用这套）

### 间距阶梯

```
--space-1: 4px    图标与文字、紧贴小件
--space-2: 8px    组件内小间隙、按钮组
--space-3: 12px   卡片内标题↔正文、列表项内
--space-4: 16px   卡片内边距（紧凑）、小屏页边距
--space-5: 24px   卡片内边距（常规）、栅格槽宽、pane 间距
--space-6: 32px   区块之间（紧凑）
--space-7: 48px   区块之间（常规）、大标题上方
--space-8: 64px   章节之间
--space-9: 80px   页面级大留白（hero 上下等）
例外档: 2px（发丝级微调）、20px（Apple regular 边距/Fluent·Atlassian 中档）、40px（32 与 48 之间）
```

依据：Carbon + Atlassian 公共子集为主干 **[实查]**，20px 取 Apple/Fluent/Atlassian **[实查+搜索补]**。
规则：margin/padding/gap 只从阶梯取；同组元素同间距；组内间距 < 组间间距至少一档（亲密性）；标题上方间距 > 下方（标题属于它引出的内容）。

### 容器与边距

- 页边距：<600px 用 16px，≥600px 用 24px（Apple/Material/Carbon 共识）。生成器页已有 margin override（SKILL.md 第 2 节：doc 1240 / sheet 1680、侧 padding 16、窄屏 12），那是生成器层的既定值，本基线不覆盖它；手写/样式 starter 页按本条。
- 内容最大宽：讲解/文档页 ≤1240px（与生成器 doc 一致）；数据密集 sheet/看板 ≤1680px；正文行长 40–60 字符（中文约 28–42 字，估算，非官方值），超宽时加栏/pane，不拉长行。
- 卡片内边距：16（紧凑/嵌套）或 24（常规/顶层）二选一，全页统一。

### 栅格与断点

- 断点骨架（取 Material 五档 **[实查]**，与 Fluent/Carbon 大致对齐）：`<600` 单栏 / `600–839` 过渡（可 2 栏低密度）/ `840–1199` 双栏或 list-detail / `1200–1599` 桌面多栏 / `1600+` 内容封顶居中，不再拉伸。
- 栏数：需要栅格时 12 栏（Fluent **[实查]**、Atlassian m 起 **[Camoucat 实查 2026-12-27]**；Material M3 不给栏数、用 pane）；企业后台式密排可用 24 栅格（Ant **[实查]**）或 16 栏（Carbon **[Camoucat 实查 2026-12-27]**），但一页只用一套。
- 槽宽：16（<840）/ 24（≥840）；槽宽固定、栏宽流体（Ant **[实查]**）。
- 经典型优先：feed 卡片流、list-detail、supporting pane（主区约 2/3）（Material **[实查]**）；纯文本页用 manuscript 单栏（Fluent **[实查]**）。

### 触控与密度

- 可点目标命中区 ≥44×44px（Apple/Carbon/Fluent；Material 48），相邻目标间隔 ≥8px 为本基线下限（Apple 原文为控件周围 padding 有边框约 12pt、无边框约 24pt）。视觉尺寸可小于 44，用 padding 扩命中区。
- 密度三档（Atlassian **[实查]** + Fluent 三层 **[实查]**）：组件内 4–8、组件间/卡片内 12–24、布局/章节 32–80。密排页（表格/看板）整体降一档，但触控目标不降。
- 响应式降档：断点变窄时沿阶梯跳一档（如 24→16、48→32），不发明新数值（Carbon **[实查]**）。

### 留白原则

- 先用留白分组和分层，线条/色块分隔是第二选择（Fluent/Carbon/Atlassian）。
- 重要元素给更大周围空间；整页至少留一处「呼吸区」，不处处填满。
- 同权重元素同间距；间距不一致 = 在声明层级差异，必须是有意的。
- 负间距只用于 bleed（冲出容器 padding）或有意重叠，且只从阶梯取负值（-2 到 -32，Atlassian space.negative）；能用容器级 bleed 解决的不用负 margin 硬拉。浮层（dropdown/menu/popover）与触发器间距取小档 4–8px（Atlassian 小档用法）。

## 未查到 / 存疑（不编造）

2026-12-27 已用 Camoucat profile2 + 东京 SOCKS 代理补查：Apple HIG layout/accessibility、Ant layout 原图、Material breakpoints 各档/grids/density/spacing tokens、Carbon 2x Grid/icons guidelines、Atlassian grid/pressable usage、Fluent layout 复查。已解决并改标 **[Camoucat 实查 2026-12-27]**：Ant 常用尺寸两数组、Material 边距/spacer/token 阶梯/触控 48dp、Carbon 栅格表与触控 44px、Atlassian 栅格断点/最大宽/触控下限 24px、Apple 控件尺寸表与 padding guidance。仍未查到：

- Apple iOS 页边距数值：HIG layout 页只说遵循系统 safe area/margins/guides，不给 compact 16pt / regular 20pt；该组数值是 UIKit 默认值的通行说法，保留 **[搜索补]**。Apple 内容最大宽同样未给。
- Material 栏数与栏槽宽：M3 官方 grids 页改用 pane + rulers，不给 4/8/12 栏与 gutter 数值；旧说法保留 **[搜索补]**，基线槽宽 16/24 是借 Material spacer 24dp 与 Atlassian/Carbon 的自定值，非 Material 官方栏槽宽。
- Fluent、Apple 内容最大宽官方未给（Fluent layout 页已用 Camoucat 复查，仍无）。
- Ant Design 触控目标最小值与组件断点数值：官方 layout 页未给，搜索亦无 Ant 自有规定（44px 说法均引 Apple/WCAG）。
- Carbon narrow/condensed 槽模式数值（16/2）本次 2x Grid 页未见，保留 **[搜索补]**。
- 中文行长 28–42 字是按 Material 40–60 字符折算的估算，非任何官方值。
