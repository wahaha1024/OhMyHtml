<div align="center">

# OhMyHtml

> *「先设计，再生成，审完才交付。」* *"Design first, generate second, review before it ships."*

**在你的 Agent 里说一句话，拿回一页能直接交付的 HTML 讲解页。**

[![GitHub stars](https://img.shields.io/github/stars/wahaha1024/OhMyHtml?style=flat-square)](https://github.com/wahaha1024/OhMyHtml/stargazers)
[![Styles](https://img.shields.io/badge/styles-17%20%26%20growing-111111?style=flat-square)](#17-种样式)
[![Skills CLI](https://img.shields.io/badge/install-npx%20skills%20add-2563EB?style=flat-square)](#安装)
[![Agents](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Codex%20%7C%20Cursor-0F172A?style=flat-square)](#安装)

🌐 **中文** · [English README →](README.en.md)

[看效果](#17-种样式) · [对比](#为什么用-ohmyhtml) · [安装](#安装) · [示例话术](#这样使唤它) · [工作方式](#工作方式) · [持续集成](#持续集成与新增样式) · [边界](#边界)

</div>

---

![17 种样式总览](styles/assets/specimens/specimens-sheet.png)

▲ 同一个示例页（导航 / 标题 / 正文 / 数字卡 / 按钮）套 17 种样式各自的 token 渲染。选风格先看图，再读样式文件——只读名字，做出来的是平均印象。

> 🆕 **最近更新**：新增四种色卡风格 Glass / Grain / Dither / Halftone（暖金弧光、纸纹锈弧、抖动点阵、半调网点）；此前新增六大官方设计系统对照的 [布局与间距基线](references/layout-spacing.md)（Apple HIG / Material 3 / Fluent 2 / Carbon / Atlassian / Ant Design）；流程加入作者打磨环与 deslop 清理、Impeccable 确定性 slop 门禁；`styles/apple.md` 补充 Apple HIG 原则；17 种样式全部配齐标准样张和总览图。

## 为什么用 OhMyHtml

普通 AI 生成的页面长一个样：紫渐变、三卡片、假编号，换个题材还是同一张脸。OhMyHtml 把「设计、选型、审查」做成默认流程，而不是靠运气抽卡。

| 维度 | 普通 AI 直出 HTML | OhMyHtml |
|---|---|---|
| 设计过程 | 直接写代码，边想边堆布局 | **EGM 默认开启**：先写一页短 brief（读者、要点出处、结构、form 五问、事实核查） |
| 视觉风格 | 每次都是随机渐变与默认卡片 | **17 种独立命名风格**（持续扩充），自带亮/暗 token、组件与 starter |
| 布局间距 | 随手写任意 `px` | 六大官方设计系统提炼的 [布局与间距基线](references/layout-spacing.md)（样式 token 优先） |
| 图表表达 | 纯文字或静态方框图 | 内置 `visual-explainer` 图层：一图一结论、首屏即答案、箭头带动词 |
| 质量把关 | 写完就交，靠人肉返工 | **四重审查默认开启**：打磨环（含 deslop）→ 金鱼冷读 → Pixelwise 量测 → Impeccable 检测 |

## 安装

```bash
npx skills add wahaha1024/OhMyHtml
```

跨 Agent 通用——Claude Code、Codex、Cursor 等支持 skills 的工具都能直接安装。

> **装完先自检**：本技能包含 7 个必需子目录：`styles/`、`egm/`、`review/`、`references/`、`answer-me-with-html/`、`visual-explainer/`、`extract-taste/`，缺一不可。安装后检查目录是否齐全，并在 Agent 中确认能看到 `oh-my-html`（如 Claude Code 的 `/skills`）。如果只拉下来了 `SKILL.md`，升级 CLI 后重装：
>
> ```bash
> npx skills@latest add wahaha1024/OhMyHtml
> ```

### git clone 兜底

```bash
# Claude Code（全局安装；单项目使用可克隆到仓库的 .claude/skills/oh-my-html）
git clone https://github.com/wahaha1024/OhMyHtml.git ~/.claude/skills/oh-my-html

# Codex（新版也读取 ~/.agents/skills/oh-my-html）
git clone https://github.com/wahaha1024/OhMyHtml.git ~/.codex/skills/oh-my-html
```

文件夹名就是技能名，克隆后重启 Agent 即可生效。

### 更新

```bash
npx skills update oh-my-html                 # npx 安装
cd ~/.claude/skills/oh-my-html && git pull   # clone 安装
```

## 这样使唤它

装好后直接说需求，复制即可试：

```text
用 Linear 风格把「什么是复利」做成一页讲解页，要有图
这张截图的风格我喜欢，提取成一个新样式加进库里（附截图或链接）
审查一下这个 HTML 页面，挑出最伤的三处并改好
用 Notion 风格把这份会议纪要排成一页，重点先行
```

不需要配置面板。说清题材和想要的风格（不说也行，默认 `blueprint`），设计、生成和审查流程会自动执行。

## 能做什么

| 能力 | 交付物 | 适用场景 / 典型耗时 |
|---|---|---|
| 文稿讲解页 | 单页 HTML，首屏即答案，图表带结论句 | 讲清一个概念、方案、复盘；10–20 min |
| 图即页面 | 机制图 / 状态机 / diff 评审 / 幻灯片整页生成 | 架构说明、流程、评审材料；10–20 min |
| 17 种命名风格 | 独立自包含样式文件（token + 组件 + starter） | 跨项目保真复用；看图选型 1 min |
| 风格混搭 | base 风格管页面 + accent 风格管浮层 | 如 ObsidianUI 页面 + Liquid Glass 浮层 |
| 提取新样式 | 参考图 / 链接 → 量测 → 新独立样式入驻 | 把喜欢的 UI 设计持续沉淀进库；15–30 min |
| 四重审查 | 打磨环（含 deslop）+ 金鱼冷读 + Pixelwise + Impeccable | 每页默认开启，交付前必过；3–5 min |

## 17 种样式

仓库会**持续集成新的高质量 UI 设计风格**。目前内置 17 种独立样式，每种样式都是一个自包含文件，自带亮/暗 token、具体组件 CSS 和 starter 模板，不依赖其他样式。

| 样式 | 样张与文件 | 温度 | 典型媒介 | 纯 HTML 还原度 | 一句话特点 |
|---|---|---|---|---|---|
| ObsidianUI | [图](styles/assets/specimens/obsidian-ui.png) · [文件](styles/obsidian-ui.md) | 安静 | 仪表盘、文档、后台 | ≈95% | 单色精密：无品牌色、纯黑暗色、1px 发丝边 |
| Liquid Glass | [图](styles/assets/specimens/liquid-glass.png) · [文件](styles/liquid-glass.md) | 中性 | 浮层材质（非整页） | ≈90% | 毛玻璃浮层：模糊 + 染色、大圆角、弹簧动效 |
| Linear | [图](styles/assets/specimens/linear.png) · [文件](styles/linear.md) | 安静 | 开发者工具、数据页 | ≈95% | 曜石暗底 `#08090A`，1px 微光描边，点缀 `#5E6AD2` |
| Vercel | [图](styles/assets/specimens/vercel.png) · [文件](styles/vercel.md) | 安静 | 开发者工具、日志页 | ≈95% | 纯黑 `#000000`，发丝灰线 + 十字准星，主按钮反白 |
| Stripe | [图](styles/assets/specimens/stripe.png) · [文件](styles/stripe.md) | 中性 | 金融/数据页、定价页 | ≈90% | 冰蓝浅底 `#F6F9FC`，垂直网格线 + 斜切紫青渐变 |
| Notion | [图](styles/assets/specimens/notion.png) · [文件](styles/notion.md) | 安静 | 长文讲解、文档、笔记 | ≈95% | 纯白底 + 暖灰提示块，Inter + 衬线标题，弱化边框 |
| Apple | [图](styles/assets/specimens/apple.png) · [文件](styles/apple.md) | 安静 | 产品页、Bento 概览 | ≈95% | 画廊浅灰 `#F5F5F7`，20px 圆角卡片，胶囊按钮 `#0071E3` |
| Teenage Engineering | [图](styles/assets/specimens/teenage-engineering.png) · [文件](styles/teenage-engineering.md) | 大胆 | 硬件/音乐、产品面板 | ≈85% | 阳极暖灰底，OLED 小屏 + 旋钮，工业橙 `#FF4F00` |
| Raycast | [图](styles/assets/specimens/raycast.png) · [文件](styles/raycast.md) | 中性 | 命令面板、效率工具 | ≈90% | 深炭底 `#111113` + 珊瑚微光，暗色毛玻璃面板 |
| Nothing | [图](styles/assets/specimens/nothing.png) · [文件](styles/nothing.md) | 大胆 | 硬件展示、仪表/发布页 | ≈85% | 哑黑底 + 点阵网格，点阵体，仅黑白与猩红 `#D71921` |
| Arc | [图](styles/assets/specimens/arc.png) · [文件](styles/arc.md) | 中性 | 个人工具、应用壳 | ≈90% | 雾紫 / 粉蓝渐变外框，悬浮纯白主视窗，`#4C5BFF` |
| Swiss & Braun | [图](styles/assets/specimens/swiss-braun.png) · [文件](styles/swiss-braun.md) | 中性 | 信息图、严格网格页 | ≈95% | 档案米白 `#F4F3EE`，1px 墨黑直线网格，信号红 |
| One-Bit Pixel | [图](styles/assets/specimens/one-bit-pixel.png) · [文件](styles/one-bit-pixel.md) | 大胆 | 个人主页、索引、时间线 | ≈90% | 1-bit 黑白像素：零圆角，抖动替代灰，反色交互 |
| Glass | [图](styles/assets/specimens/glass.png) · [文件](styles/glass.md) | 安静 | 产品 hero、发布页 | ≈90% | 近黑暖底，一道暖金弧光是唯一亮部，奶油金 + 鼠尾草冷侧 |
| Grain | [图](styles/assets/specimens/grain.png) · [文件](styles/grain.md) | 中性 | 编辑式讲解、品牌页 | ≈90% | 米纸纸纹底，锈红—橄榄—深蓝弧带，衬线标题 |
| Dither | [图](styles/assets/specimens/dither.png) · [文件](styles/dither.md) | 大胆 | 海报式讲解、发布页 | ≈90% | 奶油纸底，三色圆点抖动弧，海报式粗排 |
| Halftone | [图](styles/assets/specimens/halftone.png) · [文件](styles/halftone.md) | 中性 | 品牌页、展览页 | ≈90% | 暖灰底，深绿—赭石半调网点弧，奶油卡片 |

> 样式没规定到的布局与间距（阶梯、栅格、断点、触控目标）统一遵循 [references/layout-spacing.md](references/layout-spacing.md)；样式自带 token 优先级更高。

要 logo / 图标 / favicon / 品牌标记时走 [references/logo.md](references/logo.md)：至少 6 个跨范式的 SVG 变体放一页对比、八条不可谈判（1–2 个核心元素、留白 ≥40%、100×100 比例尺、单色克制、单一焦点……）、范式与含义对照、12 种 CSS 展示背景（原则改编自 op7418/logo-generator-skill，MIT，只吸收原则、不打包文件、不接生图 API；点名样式的 token 管颜色与字体）。

页面带交互组件（tab、菜单、弹窗、对话框、评分、步进器、拖拽排序……）时遵循 [references/interaction.md](references/interaction.md)：组件由行为零件拼装（焦点、键盘、选择、浮层、关闭、ARIA），单文件原生 JS/CSS 实现——复合控件一个 Tab 停靠点+方向键漫游、模态焦点陷阱与回焦、Esc 只关最上层、选择模型逐控件声明、拖拽必有键盘替代、异步反馈走 live region（原则改编自 Vercel Labs UI SDK，Apache-2.0，只吸收原则、不装包；外观仍归样式 token）。

页面里的中文长文遵循 [references/chinese-prose.md](references/chinese-prose.md) 去 AI 味：只处理语料实测显著的信号（「不是A而是B」对举、同义词轮换、结构切太碎、结论提示冒号、衔接过度顺滑……），已否决的（黑名单词、首先/其次、「这意味着」）永不据此删改；最小改动、信息守恒、不制造参差（原则改编自 larashero3-dotcom/lieflat-less-ai-tone，**CC BY-NC 4.0 非商业**，只吸收原则、不打包文件；商用前移除）。

### 单独使用

1. 打开对应 `styles/<name>.md`；
2. 复制亮/暗 token 块进页面的 `<style>`；
3. 按需复制组件类，或直接从文件里的 starter 模板改起。

### 混搭（可选，非默认）

1. 选 **base 风格**负责页面（背景、字体、实色表面、流内按钮）；
2. 选 **accent 风格**只负责明确划给它的表面（如浮动玻璃面板）；
3. 保留两套 token，确保命名空间不冲突（如 `--glass-*`）；
4. 用一句话明确边界，避免 accent 风格渗进正文流。

现成配方示例：[styles/recipes/obsidian-plus-glass.md](styles/recipes/obsidian-plus-glass.md)（ObsidianUI 页面 + Liquid Glass 浮层）。

## 工作方式

```text
EGM 设计 brief → 生成页面（answer-me-with-html + visual-explainer）→ 套用 styles/ 风格 → 四重审查 → 交付
```

1. **先设计（EGM，默认开启）**：写一页短 brief——读者与目标、带出处的要点、结构、风格选择、不做什么，外加 form 五问（叙事角色 / 观众距离 / 视觉温度 / 容量 / 视觉母题）与事实核查。详见 [egm/README.md](egm/README.md)。
2. **再生成**：内置 `answer-me-with-html` 为主生成器，`visual-explainer` 作图层辅助（一图一结论、首屏即答案、箭头带动词、每个数字配图）。当页面本身就是图（图表、状态机、diff 评审、幻灯片）时，由 `visual-explainer` 整页接管。
3. **套风格**：先看[总览图](styles/assets/specimens/specimens-sheet.png)选型，再读对应样式文件。
4. **四重审查（默认开启）**：
   - **作者打磨环 + deslop 清理**：逐屏截图自查，记录并修复最伤的三处，删掉多余文字、边框、KPI 块与装饰（清单见 `SKILL.md` 4.1）。
   - **金鱼冷读**：新开一个无对话历史的子代理，只看 brief、HTML 和样式文件，按 `[P0]`–`[P3]` 挑刺。
   - **Pixelwise 量测**：本地确定性审计对比度、字号、触控目标与 token 漂移。
   - **Impeccable 检测**：调用外部本地技能（`~/workspace/custom-skills/impeccable/`，不打包进本仓库）运行 `npx impeccable detect` 执行 63 条 slop 规则门禁；CLI 不可用时会明确说明，不假装跑过。

```bash
npx pixelwise <file|url> --no-ai --lang zh   # 本地审计，可加 --design-system 对照样式 token
```

复杂任务（新样式、多页/交互、需求含糊）走完整 EGM 环：头脑风暴 → 设计文档 → 五阶段金鱼评审 → 定稿 → 实现。

> 运行说明：金鱼冷读需要支持新开子代理的 harness（如 Claude Code 的 Task、Codex 的 subagent）；Pixelwise 需要 Node 22+ 与 Chromium。

## 持续集成与新增样式

本项目会持续收集并沉淀好用的 UI 设计语言。如果你有喜欢的网站、App 或截图，也欢迎通过 Issue 推荐，或按下面的流程提交新样式 PR：

1. **量测参考**：用内置 `extract-taste` 对 URL / 图片 / 视频做量测，生成 taste canvas（4–12 个角色命名 `:root` 值、3–6 条编号规则、6–14 个元素件，含 Application 泛化验证）。量测值优先于目测值（目测标 `≈`），不复制来源的 logo、照片和字体文件。
2. **编写独立文件**：新建 `styles/<style-name>.md`，自包含亮/暗 token、组件 CSS、starter 模板、元数据头（温度 / 适配媒介 / 还原度 / 中文排印注意）和 checklist，不依赖其他样式。
3. **同步索引与样张**：在 `README.md`、`README.en.md` 和 `SKILL.md` 的样式表各加一行并更新计数；渲染样张进 `styles/assets/specimens/` 并重新生成 `specimens-sheet.png`。
4. **QA 验收**：渲染 starter 并通过 Pixelwise 审计后交付；如与现有样式搭配良好，可在 `styles/recipes/` 新增可选配方。

## 边界

- **个人审美精选**：内置风格代表作者持续筛选的实用设计，不是包罗万象的通用设计系统；不合口味可用 `extract-taste` 定制自己的。
- **样式独立不合并**：刻意的取舍——保真复用优先于一键换肤，混搭需手动划清边界。
- **审查默认开启有时间成本**：每页会多出几分钟和一轮子代理调用；赶时间时可以明确要求跳过。
- **样张是近似呈现**：用于看图初筛，实际生成时必须阅读完整样式文件。
- **纯 HTML 还原度有上限**：通常在 85–95% 区间（各样式文件头已标注），字体多为开源替代，不含 WebGL 级特效。
- **子技能保持原样**：`answer-me-with-html/`、`visual-explainer/`、`extract-taste/` 为 verbatim 打包（后两者为 MIT，见各自 `LICENSE`），请勿直接修改。

## 仓库结构

```text
OhMyHtml/
├── SKILL.md                  # 技能本体（设计 → 生成 → 套风格 → 审查）
├── README.md / README.en.md  # 项目索引（中文 / English）
├── egm/
│   ├── README.md             # EGM：默认开启的设计 + 金鱼评审
│   └── page_brief_template.md
├── references/
│   ├── layout-spacing.md     # 六大设计系统对照提炼的布局与间距基线
│   ├── logo.md               # logo/品牌标记原则
│   ├── interaction.md        # 交互行为规范（键盘/焦点/ARIA）
│   ├── color.md              # 配色推导原则（Lab/OKLCH 插值、色阶、对比度）
│   ├── typography.md         # 排版原则（断行、字距、等宽数字、字体度量对齐）
│   ├── wording.md            # 界面文案原则（按钮动词+宾语、错误说法、撤销优先）
│   ├── deslop.md             # 去 slop 清单（文案/界面/布局/行为）
│   └── chinese-prose.md      # 中文文案去 AI 味（CC BY-NC）
├── review/
│   └── README.md             # 四重审查指南 + 现有 UI 重设计审计（Norman/Krug 提问清单、before/after 交付格式）
├── styles/
│   ├── *.md                  # 17 种独立自包含样式（持续新增）
│   ├── assets/
│   │   ├── specimens/        # 每种样式的标准样张 + 总览图
│   │   ├── 10-styles/        # 参考图 01–10
│   │   └── one-bit-pixel/    # 参考截图（亮 + 暗）
│   └── recipes/
│       └── obsidian-plus-glass.md  # 可选配方：Obsidian 页面 + 玻璃浮层
├── answer-me-with-html/      # 主生成器：文稿讲解页（勿改）
├── visual-explainer/         # 图层辅助；图即页面时整页生成（MIT，勿改）
└── extract-taste/            # 风格摄入：参考 → 量测 → 新样式（MIT，勿改）
```

## 如果对你有帮助

如果 OhMyHtml 帮你少画了几次「AI 默认紫渐变页面」，欢迎点个 **Star** 关注后续新样式更新，也欢迎在 Issue 里贴出你希望收录的 UI 设计参考。
