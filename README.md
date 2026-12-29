🌐 **中文** · [English README →](README.en.md)

# OhMyHtml

> *「先设计，再生成，审完才交付。」* *"Design first, generate second, review before it ships."*

**在你的 agent 里说一句话，拿回一页能直接交付的 HTML 讲解页。**

普通 AI 生成的页面长一个样：紫渐变、三卡片、假编号，换个题材还是同一张脸。OhMyHtml 反过来——每一页先写设计 brief 再动手，套的是 13 种各自独立、保真复用的命名风格，交付前过四重审查：作者逐屏看截图自查、一个没看过对话的「金鱼」冷读挑刺、Pixelwise 量测对比度与字号、Impeccable 确定性 slop 检测。不是「AI 做的还行」，是看起来像认真设计过的。

![13 种样式总览](styles/assets/specimens/specimens-sheet.png)

▲ 同一个示例页（导航 / 标题 / 正文 / 数字卡 / 按钮）套 13 种样式各自的 token 渲染。选风格先看图，再读样式文件——只读名字，做出来的是平均印象。

看效果 · [安装](#安装--install) · [示例话术](#这样使唤它) · [能做什么](#能做什么) · [13 种样式](#13-种样式) · [工作方式](#工作方式) · [边界](#边界--limitations)

> 🆕 **最新更新**：13 种样式各有了标准样张和一张总览图，选风格先看图；审查清单新增反 slop「黄灯」一组（eyebrow 小标签、假编号、单词换色、按钮尾箭头、暖奶油底+衬线+陶土色的默认外观自检）；流程加入作者打磨环（逐屏截图、写最伤三处、改完再截）；brief 模板加了 form 五问和事实核查段；每个样式文件头标注温度、适配媒介、纯 HTML 还原度和中文排印注意。

---

## 安装 · Install

```bash
npx skills add wahaha1024/OhMyHtml
```

跨 agent 通用——Claude Code、Codex、Cursor 等支持 skills 的 agent 都能装。

> **装完先自检**：这个 skill 不只是 `SKILL.md` 一个文件，`styles/`、`egm/`、`review/`、`answer-me-with-html/`、`visual-explainer/`、`extract-taste/` 六个子目录缺一不可。装完看一眼安装目录，子目录齐全、且在 agent 里能看到这个 skill（Claude Code 里 `/skills`），才算装好。如果只有 `SKILL.md`，多半是 `skills` CLI 版本太旧，升级后再装：
>
> ```bash
> npx skills@latest add wahaha1024/OhMyHtml
> ```

### git clone 兜底

```bash
# Claude Code（全局，所有项目可用；单项目则克隆到该仓库的 .claude/skills/oh-my-html）
git clone https://github.com/wahaha1024/OhMyHtml.git ~/.claude/skills/oh-my-html

# Codex（新版也读 ~/.agents/skills/oh-my-html，装不上时换这个路径）
git clone https://github.com/wahaha1024/OhMyHtml.git ~/.codex/skills/oh-my-html
```

文件夹名就是技能名，克隆完重启 agent。Muse 从工作区直接加载本仓库，无需单独安装。

### 更新

```bash
npx skills update oh-my-html        # npx 安装的
cd ~/.claude/skills/oh-my-html && git pull   # clone 安装的
```

## 这样使唤它

装好后直接说话，复制就能试：

```
「用 Linear 风格把『什么是复利』做成一页讲解页，要有图」
「这张截图的风格我喜欢，提取成一个新样式加进库里」（附图或链接）
「审查一下这个 HTML 页面，挑出最伤的三处并改好」
「用 Notion 风格把这份会议纪要排成一页，重点先行」
```

没有按钮、没有面板。说清题材和想要的风格（不说也行，默认 blueprint），剩下的设计、生成、审查它自己跑完。

## 能做什么

| 能力 | 交付物 | 适用场景 / 典型耗时 |
|---|---|---|
| 文稿讲解页 | 单页 HTML，首屏即答案，图表带结论句 | 讲清一个概念、方案、复盘；10–20 min |
| 图即页面 | 图表 / 状态机 / diff 评审 / 幻灯片整页生成 | 机制图、流程、评审材料；10–20 min |
| 13 种命名风格 | 独立样式文件：token + 组件 + starter | 同一风格跨项目保真复用；选图 1 min |
| 风格混搭 | base 风格管页面 + accent 风格管浮层 | 如 ObsidianUI 页面 + Liquid Glass 浮层 |
| 提取新样式 | 参考图/链接 → 量测 → 新独立样式入驻 | 看到喜欢的设计想留下来；15–30 min |
| 四重审查 | 打磨环 + 金鱼冷读 + Pixelwise 量测 + Impeccable 检测 | 每页默认开，交付前必过；3–5 min |

## 13 种样式

| 样式 | 样张 | 一句话 |
|---|---|---|
| ObsidianUI | [图](styles/assets/specimens/obsidian-ui.png) · [文件](styles/obsidian-ui.md) | 单色精密：无品牌色、纯黑暗色、1px 发丝边，Inter + Inter Tight |
| Liquid Glass | [图](styles/assets/specimens/liquid-glass.png) · [文件](styles/liquid-glass.md) | 毛玻璃材质，给浮层用：对话框、气泡、浮动导航，模糊+染色、大圆角、弹簧动效 |
| Linear | [图](styles/assets/specimens/linear.png) · [文件](styles/linear.md) | 精密暗黑派：曜石暗底 #08090A，1px 微光描边，零投影，点缀 #5E6AD2 |
| Vercel | [图](styles/assets/specimens/vercel.png) · [文件](styles/vercel.md) | 极致黑白派：纯黑 #000000，发丝灰线 + 十字准星，Geist，主按钮反白 |
| Stripe | [图](styles/assets/specimens/stripe.png) · [文件](styles/stripe.md) | 金融精密派：冰蓝浅底 #F6F9FC，垂直网格线 + 斜切紫青渐变，主色 #635BFF |
| Notion | [图](styles/assets/specimens/notion.png) · [文件](styles/notion.md) | 温润文档派：纯白底 + 暖灰提示块，Inter + Newsreader 衬线标题，弱化边框 |
| Apple | [图](styles/assets/specimens/apple.png) · [文件](styles/apple.md) | 光感留白派：画廊浅灰底 #F5F5F7，20px 大圆角 Bento 卡，SF Pro，胶囊按钮 #0071E3 |
| Teenage Engineering | [图](styles/assets/specimens/teenage-engineering.png) · [文件](styles/teenage-engineering.md) | 工业硬件派：阳极暖灰底，深黑 OLED 小屏 + 圆旋钮，全站等宽大写，工业橙 #FF4F00 |
| Raycast | [图](styles/assets/specimens/raycast.png) · [文件](styles/raycast.md) | 效率毛玻璃派：深炭底 #111113 + 珊瑚微光，暗色半透玻璃命令面板 |
| Nothing | [图](styles/assets/specimens/nothing.png) · [文件](styles/nothing.md) | 点阵机械派：哑黑底 + 点阵网格，像素点阵体，全屏仅黑白与猩红 #D71921 |
| Arc | [图](styles/assets/specimens/arc.png) · [文件](styles/arc.md) | 情绪色彩派：雾紫 / 粉蓝渐变外框，悬浮纯白主视窗，点缀 #4C5BFF |
| Swiss & Braun | [图](styles/assets/specimens/swiss-braun.png) · [文件](styles/swiss-braun.md) | 功能主义极简：档案米白底 #F4F3EE，1px 墨黑直线网格，Helvetica，信号红 #E60012 |
| One-Bit Pixel | [图](styles/assets/specimens/one-bit-pixel.png) · [文件](styles/one-bit-pixel.md) | 1-bit 黑白像素：零色彩、零圆角，抖动图案代替灰色，反色交互、阶梯动效 |

每种样式**独立自包含**：一个文件，自带 token、组件和 starter 模板，单独拿走就能用。混搭可选、永不默认，样式之间**永不合并**成一个绑定风格。

样式没规定到的布局/间距（间距阶梯、栅格、断点、触控目标）走 [references/layout-spacing.md](references/layout-spacing.md)：Apple HIG / Material 3 / Fluent 2 / Carbon / Atlassian / Ant Design 六家官方规范对照提炼的通用基线，不是新样式，样式 token 优先于它。

### 单独用一种样式

1. 打开样式文件；
2. 把 token 块（亮 + 暗）复制进你页面的 `<style>`；
3. 复制需要的组件类（按钮、卡片、对话框……）；
4. 或者直接从它的 starter 模板（完整 demo 页）改起。

每个样式文件不依赖仓库里任何其他文件。不想混搭，就不要引入第二种样式。

### 混搭（可选）

1. 选 **base 风格**——管整个页面（背景、字体、实色表面、流内按钮）；
2. 选 **accent 风格**——只管你明确划给它的表面（如浮动玻璃面板），用它自己的 token；
3. 两套 token 都保留、命名空间不冲突（accent 的 token 本就有独立前缀，如 `--glass-*`）；
4. 边界一句话说清：哪些表面归哪种风格，别让 accent 漏进页面流。

现成配方一例（非默认）：[styles/recipes/obsidian-plus-glass.md](styles/recipes/obsidian-plus-glass.md) —— ObsidianUI 做页面，Liquid Glass 做浮层。

## 工作方式

装好后 agent 默认这样跑，不用你盯：

1. **先设计**（EGM，大象–金鱼模型，默认开）：写一页短 brief——读者与目标、带出处的要点、结构、风格选择、不做什么，外加 form 五问（叙事角色 / 观众距离 / 视觉温度 / 容量 / 视觉母题）和事实核查（产品、版本、规格先查证再写）。见 [egm/README.md](egm/README.md)。
2. **再生成**：内置 `answer-me-with-html` 是主生成器（你只写内容稿，它的 `am` CLI 管版式、配色、暗色和图表），`visual-explainer` 做图层辅助——一图一结论、首屏即答案、箭头带动词、每个数字配图。页面本身就是图（图表、状态机、diff 评审、幻灯片）时由 `visual-explainer` 整页接管。
3. **套风格**：13 种里选一，或按配方混搭。选之前先看[总览图](styles/assets/specimens/specimens-sheet.png)。
4. **四重审查**（默认开）：作者打磨环逐屏截图、写最伤三处、改完再截，环内含一遍 deslop 清理——逐节删掉不需要的文字、边框、KPI 块和装饰，清单见 `SKILL.md` 4.1（原则改编自 gwevans/skills 的 deslop-ui，MIT，只吸收原则、不打包文件；点名样式与项目规则优先）；金鱼冷读——一个全新子代理只看 brief、HTML 和样式文件，不带对话历史；Pixelwise 量测——对比度、字号、token 一致性等确定性规则；Impeccable 检查——外部本地技能（`~/workspace/custom-skills/impeccable/`，不打包进本仓库）以 `npx impeccable detect` 做 63 条确定性 slop 门禁，critique 打分排序、audit 补无障碍/性能/响应式，bolder/quieter/distill 等 steer 词汇作修订语言（点名样式与项目规则优先，其 DESIGN.md 不覆盖 styles/；CLI 不可用时明说、不假装跑过）。品味级模板装饰（假编号、单词换色、尾箭头……）走反 slop 黄灯清单，靠删装饰修，不靠发明 token。见 [review/README.md](review/README.md)。

```bash
npx pixelwise <file|url> --no-ai --lang zh   # Pixelwise 本地审计，--design-system 对照样式 token
```

复杂活（新样式、多页/交互、需求含糊）走完整 EGM 环：头脑风暴 → 设计文档 → 五阶段金鱼评审 → 定稿 → 实现。

注意：金鱼冷读需要能开全新子代理的 harness（Claude Code 的 Task、Codex 的 subagent）；开不了时 skill 会明说，不拿自审冒充。Pixelwise 需要 Node 22+ 和 Chromium。

## 新增一种样式

给一个视觉参考（URL、图片、视频、App、截图），内置 `extract-taste` 先量测成 taste canvas（4–12 个角色命名的 `:root` 值、3–6 条编号规则、6–14 个元素件，Application 件验证风格能泛化），过 check 和并排 compare，再转成独立的 `styles/<name>.md` 入驻。量测值胜过目测，目测值标 `≈`；不复制来源的 logo、照片、字体文件，参考图只作素材存在 `styles/assets/<style-name>/`。

入驻约定——一种样式一个自包含文件：

1. 在 `styles/` 新建 `<style-name>.md`；
2. 自带 token（亮 + 暗）、具体 CSS 组件、独立 starter 模板，不依赖其他样式；
3. 文件头形状与现有样式一致：一行 standalone 说明、来源链接、几句外观描述，然后 token、字体、组件、亮暗处理、Do/Don't、starter、checklist，并标注温度 / 适配 / 还原度 / 中文排印注意；
4. 在上面的样式表和 `SKILL.md` 的表里各加一行，并渲染一张样张进 `styles/assets/specimens/`、更新总览图；
5. 和现有样式搭得好可加配方到 `styles/recipes/`——标明可选，永不默认；配方引用样式文件，不复制 token；
6. 渲染 starter 并跑 Pixelwise 审计，通过才交付。

## 边界 · Limitations

- **个人工具包**：13 种风格是作者自己的品味精选，不是通用设计系统；不合口味就用 extract-taste 换成你的。
- **样式独立不合并**：这是刻意的——保真复用优先于「一键换肤」；混搭要手动划边界。
- **审查默认开有成本**：每页多花几分钟和一轮子代理调用；赶时间可以明说跳过，但默认不跳。
- **样张是近似呈现**：同一示例页套 token 渲染，字体走本机回退；定位是选风格看图短名单，不替代读样式文件。
- **还原度有上限**：纯 HTML/CSS 对原品牌的还原约 85–95%（各样式文件头有标注），字体多为开源替代，无 WebGL 级效果。
- 内置的 `answer-me-with-html/`、`visual-explainer/`、`extract-taste/` 是 verbatim 打包的子 skill（后两者 MIT，见各自 `LICENSE`），不要直接改它们。

## 仓库结构

```
OhMyHtml/
├── SKILL.md                  # 技能本体（设计 → 生成 → 套风格 → 审查）
├── README.md / README.en.md  # 本索引（中文 / English）
├── egm/
│   ├── README.md             # EGM：默认开的设计 + 金鱼评审
│   └── page_brief_template.md
├── styles/
│   ├── obsidian-ui.md        # ObsidianUI
│   ├── liquid-glass.md       # Liquid Glass
│   ├── linear.md             # Linear 精密暗黑派
│   ├── vercel.md             # Vercel 极致黑白派
│   ├── stripe.md             # Stripe 金融精密派
│   ├── notion.md             # Notion 温润文档派
│   ├── apple.md              # Apple 光感留白派
│   ├── teenage-engineering.md # Teenage Engineering 工业硬件派
│   ├── raycast.md            # Raycast 效率毛玻璃派
│   ├── nothing.md            # Nothing 点阵机械派
│   ├── arc.md                # Arc 情绪色彩派
│   ├── swiss-braun.md        # Swiss & Braun 功能主义极简
│   ├── one-bit-pixel.md      # One-Bit Pixel 1-bit 黑白像素
│   ├── assets/
│   │   ├── specimens/        # 每样式一张标准样张 + 总览图
│   │   ├── 10-styles/        # 参考图 01–10
│   │   └── one-bit-pixel/    # 参考截图（亮 + 暗）
│   └── recipes/
│       └── obsidian-plus-glass.md  # 可选配方：Obsidian 页面 + 玻璃浮层
├── review/
│   └── README.md             # 四重审查指南（打磨环 / 金鱼 / Pixelwise / Impeccable / 黄灯）
├── answer-me-with-html/      # 主生成器：文稿讲解页（勿改）
├── visual-explainer/         # 图层辅助；图即页面时整页生成（MIT，勿改）
└── extract-taste/            # 风格摄入：参考 → 量测 → 新样式（MIT，勿改）
```
