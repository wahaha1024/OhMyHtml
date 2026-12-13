# OhMyHtml

My personal HTML toolkit: **design + styles + page generation + review**, as one usable skill.

- **Design (EGM)** — every page is designed first with the Elephant-Goldfish Model: the Elephant drafts a short page brief, a Goldfish (fresh subagent, no conversation history) reviews the finished page cold, and you approve. Design is on by default, not opt-in. See [egm/README.md](egm/README.md).
- **Styles** — a small library of independent, self-contained HTML styles. Use one on its own, reuse it across projects, or mix two.
- **Style intake (extract-taste)** — new styles enter through the bundled `extract-taste` skill: give it a visual reference (URL, image, video, app, screenshot) and it measures the reference into a taste canvas (role-named `:root` values, numbered rules, element pieces incl. Palette/Fonts/Type scale/Signature/Application), which is then converted into a new independent style file in `styles/`. It does not generate pages and does not replace `styles/`; it only feeds new styles in.
- **Page generation** — the bundled `answer-me-with-html` skill is the primary generator: it turns an answer into a one-page visual HTML explainer （文稿讲解页）. The bundled `visual-explainer` skill **assists** it as the figure layer — better figures, diagrams, and motion inside those pages — and takes over as the full generator only when the figure IS the page (a diagram, state machine, diff/plan review, or slide deck). Assist by default, take over when the figure IS the page.
- **Review** — every HTML page gets a Goldfish review plus a Pixelwise audit before it is delivered. Review is on by default, not opt-in.

## Styles

| Style | File | One line |
|---|---|---|
| ObsidianUI | [styles/obsidian-ui.md](styles/obsidian-ui.md) | Monochrome and precise: no brand hue, pure-black dark mode, hairline 1px borders, Inter + Inter Tight. |
| Liquid Glass | [styles/liquid-glass.md](styles/liquid-glass.md) | Frosted-glass material for floating surfaces: dialogs, popovers, toasts, floating nav — blur + tint, large radii, spring motion. |
| Linear | [styles/linear.md](styles/linear.md) | 精密暗黑派 — 克制暗黑 · 微光描边：曜石暗底 #08090A，1px 微光描边，零投影，Inter + Geist Mono，点缀 #5E6AD2。 |
| Vercel | [styles/vercel.md](styles/vercel.md) | 极致黑白派 — 极致黑白 · 工程极简：绝对纯黑 #000000，1px 发丝灰线 + 十字准星，Geist，主按钮反白。 |
| Stripe | [styles/stripe.md](styles/stripe.md) | 金融精密派 — 网格线 · 高级渐变：冰蓝浅底 #F6F9FC，垂直网格线 + 斜切紫青渐变，Plus Jakarta Sans，主色 #635BFF。 |
| Notion | [styles/notion.md](styles/notion.md) | 温润文档派 — 文档感 · 温润暖灰：纯白底 + 暖灰提示块，Inter + Newsreader 衬线标题，弱化边框。 |
| Apple | [styles/apple.md](styles/apple.md) | 光感留白派 — 大留白 · 柔和弥散：画廊浅灰底 #F5F5F7，20px 大圆角 Bento 卡片，SF Pro，全圆胶囊按钮 #0071E3。 |
| Teenage Engineering | [styles/teenage-engineering.md](styles/teenage-engineering.md) | 工业硬件派 — 工业硬件 · 等宽字体：阳极暖灰底，深黑 OLED 小屏 + 圆旋钮，全站等宽大写，工业橙 #FF4F00。 |
| Raycast | [styles/raycast.md](styles/raycast.md) | 效率毛玻璃派 — 效率工具 · 暗色毛玻璃：深炭底 #111113 + 珊瑚微光，暗色半透玻璃命令面板，Inter + Geist Mono。 |
| Nothing | [styles/nothing.md](styles/nothing.md) | 点阵机械派 — 点阵像素 · 机械感：哑黑底 + 点阵网格，像素点阵体，全屏仅黑白与猩红 #D71921。 |
| Arc | [styles/arc.md](styles/arc.md) | 情绪色彩派 — 情绪色彩 · 柔和边框：雾紫 / 粉蓝渐变外框，悬浮纯白主视窗，Plus Jakarta Sans，点缀 #4C5BFF。 |
| Swiss & Braun | [styles/swiss-braun.md](styles/swiss-braun.md) | 功能主义极简 — 瑞士铁路 · 博朗功能主义：档案米白底 #F4F3EE，1px 墨黑直线网格，Helvetica，信号红 #E60012。 |
| One-Bit Pixel | [styles/one-bit-pixel.md](styles/one-bit-pixel.md) | 1-bit 黑白像素：白纸黑墨 / 黑纸白墨，零色彩、零圆角，抖动图案代替灰色填充，Silkscreen + Pixelify Sans + IBM Plex Mono + Jersey 15，反色交互、阶梯动效。 |


Each style is **independent and self-contained**: one file, with its own tokens, components, and starter template. Use any style on its own, or mix two styles together. Mixing is optional, never the default — and styles are never merged into one bound style.

### Use a single style on its own

1. Open the style's file.
2. Copy its token block (light + dark) into your page's `<style>`.
3. Copy the component classes you need (buttons, cards, dialog, …).
4. Or start from the style's standalone starter template (a complete demo page) and edit it.

Each style file works without any other file in this repo. Do not import a second style unless you actually want to mix.

### Mix styles (optional)

1. Pick the **base style** — it owns the page (background, typography, solid surfaces, buttons in flow).
2. Pick the **accent style** — it owns only the surfaces you explicitly give it (e.g. floating glass panels), using its own tokens.
3. Keep both token blocks, namespaced so they don't collide (the accent style's tokens already use distinct names, e.g. `--glass-*`).
4. Keep the boundary explicit: decide in one sentence which surfaces belong to which style, and don't let the accent style leak into the page flow.

One example recipe (not the default):

- [styles/recipes/obsidian-plus-glass.md](styles/recipes/obsidian-plus-glass.md) — ObsidianUI as the page, liquid glass for floating surfaces.

## Install

This repo is a skill: a folder with `SKILL.md` directly inside it.
Clone the whole repo into your agent's skills directory — the folder
name is the skill name. Restart the agent afterwards, then check it
loaded (in Claude Code: `/skills`).

### Claude Code

```bash
git clone https://github.com/wahaha1024/OhMyHtml.git ~/.claude/skills/oh-my-html
```

Global install, available in every project. For one project only,
clone it into that repo instead: `.claude/skills/oh-my-html`.

### Codex

```bash
git clone https://github.com/wahaha1024/OhMyHtml.git ~/.codex/skills/oh-my-html
```

Global install. Newer Codex versions also read
`~/.agents/skills/oh-my-html` — if `~/.codex/skills/` does not load,
use that path instead. For one project only:
`.codex/skills/oh-my-html` (or `.agents/skills/oh-my-html`).

### Muse

Muse loads this repo as a skill from its workspace; no separate
install step is needed there.

### Update

```bash
cd ~/.claude/skills/oh-my-html   # or ~/.codex/skills/oh-my-html
git pull
```

## Use as a skill

Once installed, the agent will:

1. **Design** the page first (EGM, default-on): write a short page brief — audience and goal, key points with sources, structure, style choice, non-goals — then generate.
2. **Generate** the page with the bundled `answer-me-with-html` skill (you write the content draft; its `am` CLI does layout, colours, dark mode, and diagrams), assisted by the bundled `visual-explainer` figure layer: one claim per figure with a caption stating it, first viewport = the answer, arrows get verbs, every number gets a picture, processes/state machines use its stepper/replay/`<ve-flow>` instead of a static box diagram. A page that is primarily a diagram, state machine, diff review, plan review, or slide deck is generated by `visual-explainer` itself, following [visual-explainer/SKILL.md](visual-explainer/SKILL.md).
3. **Style** it with one of the styles above — or a mix, per the recipes guidance.
4. **Review** it twice before delivering — first a Goldfish review by a fresh subagent that only sees the brief, the HTML, and the style file(s), then a Pixelwise audit; fix the findings, re-check. Review is default-on. For complex work (new style, multi-page / interactive, ambiguous requirements), use the full EGM loop in [egm/README.md](egm/README.md): brainstorm → draft a design doc → 5-stage Goldfish review → resolve → implement.

The skill file is [SKILL.md](SKILL.md). The primary page generator lives in [answer-me-with-html/](answer-me-with-html/) (copied verbatim, do not modify); its figure layer, [visual-explainer/](visual-explainer/) (also copied verbatim, MIT — see its `LICENSE`), assists it by default and generates diagram-first pages itself. New styles from a reference enter through [extract-taste/](extract-taste/) (also copied verbatim, MIT — see its `LICENSE`): measure the reference into a taste canvas, convert the canvas into an independent `styles/<name>.md`, index it, Pixelwise-QA the starter. The review guide is [review/README.md](review/README.md).

Notes for Claude Code / Codex: the Goldfish review needs a fresh
subagent (Claude Code: Task tool; Codex: subagent spawn). If the
harness cannot spawn one, the skill says so instead of relabelling a
self-review. Pixelwise needs Node 22+ and a Chromium; see
`review/README.md`.

## Review (default-on)

Every HTML page is audited with the Pixelwise CLI before delivery:

```bash
npx pixelwise <file|url> --no-ai --lang zh
```

`--no-ai` keeps it fully local, `--lang zh` gives a Chinese report, `--design-system` checks the page against the style's tokens. Findings are fixed in severity order (contrast and accessibility first), then the audit is re-run to confirm. See [review/README.md](review/README.md).

## Add a new style later

When the style comes from a visual reference (URL, image, video, app, screenshot), intake goes through the bundled [extract-taste](extract-taste/SKILL.md) front-end first: measure the reference into a `taste/<slug>/` canvas (4–12 role-named `:root` values, 3–6 numbered rules, 6–14 element pieces; the Application piece validates the style generalizes), run its check and side-by-side compare, then convert the canvas into the style file below. Measured values beat eyeballed ones; eyeballed values stay marked `≈`; never copy the source's logo, photos, or font files — the source image is kept only as a reference asset under `styles/assets/<style-name>/`.

Convention — one self-contained file per style:

1. Create `<style-name>.md` in `styles/`.
2. It must be usable on its own: its own tokens (light + dark), its own components (concrete CSS), and its own standalone starter template (a complete demo page). No dependency on any other style file.
3. Keep the file's header in the same shape as the existing ones: a one-line "standalone style" note, a source link, then the look in a few sentences, tokens, typography, components, dark/light handling, Do/Don't, starter, and a checklist.
4. Add one row to the Styles table above (name, file, one-line description), and to the table in `SKILL.md`.
5. If the new style mixes well with an existing one, you may add a recipe under `styles/recipes/` — clearly labeled as optional, never as the default. Recipes reference the style files; they don't duplicate their tokens.
6. Render the starter and run the Pixelwise audit on it before delivering the new style.

## Structure

```
OhMyHtml/
├── SKILL.md                  # the skill (design → generate → style → review)
├── README.md                 # this index
├── egm/
│   ├── README.md             # EGM for OhMyHtml (default-on design + Goldfish review)
│   └── page_brief_template.md
├── styles/
│   ├── obsidian-ui.md        # ObsidianUI — standalone style
│   ├── liquid-glass.md       # Liquid Glass — standalone style
│   ├── linear.md             # Linear — 精密暗黑派 (01)
│   ├── vercel.md             # Vercel — 极致黑白派 (02)
│   ├── stripe.md             # Stripe — 金融精密派 (03)
│   ├── notion.md             # Notion — 温润文档派 (04)
│   ├── apple.md              # Apple — 光感留白派 (05)
│   ├── teenage-engineering.md # Teenage Engineering — 工业硬件派 (06)
│   ├── raycast.md            # Raycast — 效率毛玻璃派 (07)
│   ├── nothing.md            # Nothing — 点阵机械派 (08)
│   ├── arc.md                # Arc — 情绪色彩派 (09)
│   ├── swiss-braun.md        # Swiss & Braun — 功能主义极简 (10)
│   ├── one-bit-pixel.md        # One-Bit Pixel — 1-bit 黑白像素
│   ├── assets/
│   │   ├── 10-styles/  # reference images 01–10
│   │   └── one-bit-pixel/  # reference screenshots, light + dark
│   └── recipes/
│       └── obsidian-plus-glass.md  # optional: Obsidian page + glass floats
├── review/
│   └── README.md             # Pixelwise QA guide (default-on review)
├── answer-me-with-html/      # primary generator: 文稿讲解页 (do not modify)
│   ├── SKILL.md
│   ├── licenses/
│   ├── references/
│   └── scripts/
├── visual-explainer/         # figure layer assisting answer-me-with-html;
│   ├── SKILL.md              #   full generator when the figure IS the page
│   ├── LICENSE               #   (MIT, copied verbatim — do not modify)
│   ├── commands/             #   diff-review, plan-review, slides, …
│   ├── kit/                  #   kit.css + render.mjs + ve-flow/tags
│   ├── references/           #   kit, diagrams, motion, plans, slides, …
│   ├── templates/
│   ├── plan/  pptx/  video/  # optional, need their own setup
│   ├── mcp/                  # optional MCP server, needs setup
│   └── extension.ts          # optional Pi extension, needs setup
└── extract-taste/            # style-intake front-end: reference → taste
    ├── SKILL.md              #   canvas → new styles/<name>.md
    ├── LICENSE               #   (MIT, copied verbatim — do not modify)
    ├── measure.mjs           #   measure URL/image/video; check + compare
    └── canvas/               #   canvas template, copied per canvas, never edited
```
