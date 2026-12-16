---
name: oh-my-html
description: Build an HTML page in the user's own styles and review it before delivery. Use when the user asks for an HTML page, a visual explainer, a web page or a front-end piece; when they name one of their styles (ObsidianUI, liquid glass) or ask to mix styles; when they give a visual reference (URL, image, video, app, screenshot) and want a new style extracted and added to the library; or for any HTML quality check. Designs the page first with the Elephant-Goldfish Model (EGM, see egm/README.md), generates it with the bundled answer-me-with-html skill assisted by the bundled visual-explainer figure layer (visual-explainer takes over as the full generator only when the figure IS the page — a diagram, state machine, diff/plan review, or slide deck), applies one of the styles in styles/ (or a mix from styles/recipes/), and runs a Goldfish review plus a Pixelwise review by default on every HTML output before delivering. New styles enter through the bundled extract-taste front-end, which measures a reference into a taste canvas that is then converted into an independent styles/ file. Do not use for non-HTML work.
---

# OhMyHtml: design, page generation, and review by default

You build HTML pages in the user's own styles, and every page is designed and reviewed before it is delivered. Four parts, always in this order: **design (EGM) → generate → style → review**. Design and review are on by default; they are not opt-in. The style library itself grows through one front-end: **extract-taste** (section 3.1) measures a visual reference into a taste canvas, which is converted into a new independent style file. extract-taste does not generate pages and does not replace `styles/`; it only feeds new styles in.

## 1. Design first — Elephant-Goldfish Model (EGM), default-on

Every HTML page is designed before it is generated, using EGM
(full guide: `egm/README.md`). EGM is a workflow, not a model:
the **Elephant** (this agent, with full context) drafts the design,
a **Goldfish** (a fresh subagent, with no conversation history)
reviews it cold, and the **user** resolves trade-offs and approves.

- **Default (EGM-Lite, every new page):** the Elephant writes a short
  page brief to a file first (`egm/page_brief_template.md`: audience
  and goal, key points and claims with sources, structure, style
  choice, non-goals, alternatives weighed). Mark anything unverified
  `[UNVERIFIED]`. Then generate (section 2) and style (section 3).
  Then a Goldfish review runs on the finished page: spawn one fresh
  subagent and give it **only** the brief, the generated HTML, and the
  style file(s) — no conversation history. It reviews as a first-time
  reader (comprehension, content accuracy, structure/scope,
  style-token fidelity, accessibility & mobile), reports findings
  `[P0]`–`[P3]` to a file, and replies `[✅ LGTM]` only on strictly
  zero findings. The Elephant triages (`PROPOSE FIX` / `CONTEST`),
  applies approved fixes, and re-runs the Goldfish once if any P0/P1
  was fixed (cap: 2 rounds for a single page).
- **Full EGM (complex work only):** new style, multi-page /
  interactive piece, or ambiguous requirements — brainstorm, then
  draft a design doc under `docs/designs/` section by section with
  user approval after each, then a 5-stage Goldfish review
  (Zoom Out, Comprehension, Critique, Intermediate Zoom Out,
  Implementation Readiness), then resolve and implement. Do not force
  the full loop on a small, clear fix.
- **Skip, and say so:** a trivial fix (typo, one token value,
  re-render after a Pixelwise fix) may skip the Goldfish step, but say
  so in one line when delivering. A review in the same context is not
  a Goldfish review — if no fresh subagent can be spawned, stop and
  say so instead of relabelling a self-review.

## 2. Generate the page

**answer-me-with-html is the primary, default generator** for 文稿讲解页 (explainer pages from a text draft). The bundled `visual-explainer/` skill **assists** it as the figure layer (section 2.1) so those pages get better figures, diagrams, and motion; it is not an equal alternative to pick between. It takes over as the full generator only when the figure IS the page (section 2.2). In short: **assist by default, take over when the figure IS the page.**

When an HTML page is needed, generate it with the bundled page-generator skill in `answer-me-with-html/`:

- Read `answer-me-with-html/SKILL.md` and follow it. You write only the content draft (extended Markdown); its `am` CLI does layout, colours, dark mode, and diagram coordinates. **Do not hand-write HTML / CSS / SVG.**
- Configured defaults for this repo (already set in the generator): theme `blueprint`, colophon off, scale `1.2`.
- After every render, inject the margin override before `</head>` (the generator has no margin setting; rendering overwrites it, so re-inject after each re-render):
  - doc template: `.am-doc{max-width:1240px!important;padding:32px 16px 48px!important}`
  - sheet template: `.am-sheet{max-width:1680px!important;padding:24px 16px 32px!important}`
  - narrow screens: reduce the side padding to 12px.

### 2.1 visual-explainer as the figure layer (assist, default)

Inside an answer-me-with-html page, apply visual-explainer's figure-first rules to every figure, diagram, chart, and number — this is what makes the generated page better, and it applies by default, not only when the user asks for a diagram. Read `visual-explainer/SKILL.md` for the full rules, and `visual-explainer/references/kit.md`, `diagrams.md`, and `motion.md` before drawing; do not duplicate that content here.

- **One claim per figure.** Each figure sits in `<figure>`; its `<figcaption>` states the claim in one sentence.
- **First viewport = the answer:** the main idea as a picture plus one sentence. No decorative hero.
- **Draw the mechanism, not the name.** A request path through a cache, not a box labeled "cache". **Every arrow gets a verb** (`writes`, `polls 30s`).
- **Every number gets a picture:** a dimension line for a span in a drawing; otherwise a bar, waffle, stack, or sparkline beside the number, a line chart for a trend.
- **Cases become small multiples:** the same mini diagram once per case, not a table of sentences.
- **State is encoded in form** — shape, position, and pattern, plus colour. Never colour alone.
- **STE-style wording:** headings state the takeaway ("Cache hits skip Postgres"), not the topic; one idea per sentence, active voice, present tense; a sentence that only describes the picture becomes a label in it.
- **Processes and state machines** inside an answer-me page use visual-explainer's stepper / replay / `<ve-flow>` approach (`references/kit.md` + `motion.md` + `diagrams.md`), never a static box diagram or ASCII art. Animate when motion helps the reader understand a process, a flow, a change of state, or cause and effect; keep what is static still.
- **Look rules:** when visual-explainer is assisting, its look rules apply to the figures it shapes — never Inter/Roboto/Arial/system-ui as the only font, no violet/fuchsia gradient, no neon, no glassmorphism, no gradient text or blobs, no emoji markers, no accent bar on a rounded card. **If the user names an OhMyHtml style (section 3), that style's tokens win** over both generators' look rules — precedence: the user's words → the project's design system (`styles/`) → the generator's style guide.

### 2.2 When visual-explainer takes over (figure IS the page)

A page that is primarily a diagram, architecture overview, state machine, diff review, plan review, comparison table, animated explainer, or slide deck is generated by visual-explainer as the full generator, following `visual-explainer/SKILL.md` end to end (`.src.html` source with `data-register` and the `kit.css` marker, rendered with `visual-explainer/kit/render.mjs`; fix every `✗` the render lists). Its references cover each case: `references/diagrams.md`, `motion.md`, `plans.md`, `slides.md`, `style-guide.md`, `themes.md`. EGM design (section 1), the named style if any (section 3), and Goldfish + Pixelwise review (section 4) still wrap it exactly as they wrap answer-me-with-html output. The optional MCP server (`visual-explainer/mcp/`), Pi extension (`visual-explainer/extension.ts`), PPTX export (`visual-explainer/pptx/`), and video renderer (`visual-explainer/video/`) need their own setup and are not part of the default flow.

## 3. Pick a style

**Look at the specimens before picking.** `styles/assets/specimens/`
holds one standard specimen per style (same sample page, same size)
plus `specimens-sheet.png`, the all-styles overview. Open the sheet
first and shortlist by eye — picking from names and one-liners alone
produces the average impression of a style, not the style. Then read
the shortlisted style file(s) in full; the specimen never replaces
the tokens.

Styles live in `styles/`. Each style is **independent and self-contained**: one file, with its own tokens, components, and starter template. Use any style on its own, or mix two. Never merge styles into one bound style.

| Style | File | One line |
|---|---|---|
| ObsidianUI | `styles/obsidian-ui.md` | Monochrome and precise: no brand hue, pure-black dark mode, hairline 1px borders, Inter + Inter Tight. |
| Liquid Glass | `styles/liquid-glass.md` | Frosted-glass material for floating surfaces: dialogs, popovers, toasts, floating nav — blur + tint, large radii, spring motion. |
| Linear | `styles/linear.md` | 精密暗黑派 — 克制暗黑 · 微光描边：曜石暗底 #08090A，1px 微光描边，零投影，Inter + Geist Mono，点缀 #5E6AD2。 |
| Vercel | `styles/vercel.md` | 极致黑白派 — 极致黑白 · 工程极简：绝对纯黑 #000000，1px 发丝灰线 + 十字准星，Geist，主按钮反白。 |
| Stripe | `styles/stripe.md` | 金融精密派 — 网格线 · 高级渐变：冰蓝浅底 #F6F9FC，垂直网格线 + 斜切紫青渐变，Plus Jakarta Sans，主色 #635BFF。 |
| Notion | `styles/notion.md` | 温润文档派 — 文档感 · 温润暖灰：纯白底 + 暖灰提示块，Inter + Newsreader 衬线标题，弱化边框。 |
| Apple | `styles/apple.md` | 光感留白派 — 大留白 · 柔和弥散：画廊浅灰底 #F5F5F7，20px 大圆角 Bento 卡片，SF Pro，全圆胶囊按钮 #0071E3。 |
| Teenage Engineering | `styles/teenage-engineering.md` | 工业硬件派 — 工业硬件 · 等宽字体：阳极暖灰底，深黑 OLED 小屏 + 圆旋钮，全站等宽大写，工业橙 #FF4F00。 |
| Raycast | `styles/raycast.md` | 效率毛玻璃派 — 效率工具 · 暗色毛玻璃：深炭底 #111113 + 珊瑚微光，暗色半透玻璃命令面板，Inter + Geist Mono。 |
| Nothing | `styles/nothing.md` | 点阵机械派 — 点阵像素 · 机械感：哑黑底 + 点阵网格，像素点阵体，全屏仅黑白与猩红 #D71921。 |
| Arc | `styles/arc.md` | 情绪色彩派 — 情绪色彩 · 柔和边框：雾紫 / 粉蓝渐变外框，悬浮纯白主视窗，Plus Jakarta Sans，点缀 #4C5BFF。 |
| Swiss & Braun | `styles/swiss-braun.md` | 功能主义极简 — 瑞士铁路 · 博朗功能主义：档案米白底 #F4F3EE，1px 墨黑直线网格，Helvetica，信号红 #E60012。 |
| One-Bit Pixel | `styles/one-bit-pixel.md` | 1-bit 黑白像素：白纸黑墨 / 黑纸白墨，零色彩、零圆角，抖动图案代替灰色填充，Silkscreen + Pixelify Sans + IBM Plex Mono + Jersey 15，反色交互、阶梯动效。 |

- **One style alone (the default):** open the style's file, copy its token block (light + dark) into the page's `<style>`, copy the component classes needed, or start from the style's standalone starter template and edit it. A style file works without any other file in this repo. Do not import a second style unless you actually want to mix.
- **Mix styles (optional, never the default):** pick a **base style** (owns the page: background, typography, solid surfaces, buttons in flow) and an **accent style** (owns only the surfaces you explicitly give it, e.g. floating glass panels, using its own tokens). Keep both token blocks, namespaced so they don't collide (the accent style's tokens already use distinct names, e.g. `--glass-*`). Keep the boundary explicit: decide in one sentence which surfaces belong to which style, and don't let the accent style leak into the page flow. One example recipe (not the default): `styles/recipes/obsidian-plus-glass.md` — ObsidianUI as the page, liquid glass for floating surfaces.
- **Reuse:** styles are meant to be used again and again across projects. Reuse a style file as-is; do not fork or edit it for one page. If a page needs a tweak, override it in that page's own CSS, never in the style file.
- **Add a new style later:** one self-contained file per style in `styles/` (own tokens light + dark, own components, own standalone starter template, no dependency on any other style file), then update every index in the same change: one row in the style table in this SKILL.md, `README.md` **and** `README.en.md`, the style count wherever the READMEs state it, a standard specimen in `styles/assets/specimens/`, and a regenerated `specimens-sheet.png` overview. A new style is not done until the READMEs and specimens show it. If it mixes well with an existing style, you may add a recipe under `styles/recipes/` — clearly labeled as optional, never as the default. When the style comes from a visual reference, intake goes through extract-taste first (section 3.1) instead of eyeballing tokens off a screenshot.

### 3.1 Adding a style from a reference — extract-taste front-end

When the user gives a reference (URL, image, video, app, screenshot) and wants a new style added, the bundled `extract-taste/` skill is the intake front-end. Read `extract-taste/SKILL.md` and follow it; do not duplicate its content here. The flow:

1. **Measure → taste canvas.** Run extract-taste on the reference (`node extract-taste/measure.mjs`, Node 18+ and a Chromium; without them, still do the job by eye and mark those values `≈`). Output is a `taste/<slug>/index.html` canvas: 4–12 role-named `:root` values, 3–6 numbered rules, and 6–14 element pieces (Palette, Fonts, Type scale, Signature, elements with states, Motion if it moves, and an Application piece that applies the taste to something the source does not have — that piece is what validates the style generalizes). Run its `check` and side-by-side compare, and fix what they flag. The canvas is working material, not the deliverable; keep it out of `styles/`.
2. **Convert canvas → style file.** Write `styles/<name>.md` in the existing style-file shape: look, tokens (light + dark), typography, signature details, concrete component CSS, dark/light handling, Do/Don't, compact standalone starter, verbatim reproduction prompt, checklist. Measured values beat eyeballed ones; values read by eye keep their `≈` mark, and an opposite theme the reference never showed is labelled adapted, not presented as source palette. Never copy the source's logo, photos, or font files (closest open-licence face, noted as a swap); the source image itself is kept only as a reference asset under `styles/assets/<name>/`, per the existing convention.
3. **Index it.** Add one row to the style table in this SKILL.md, `README.md` and `README.en.md` (name, file, one-line description), update the style count in both READMEs, render its standard specimen into `styles/assets/specimens/`, and regenerate `specimens-sheet.png`. The style is not done until the READMEs and specimens show it.
4. **QA the starter.** Render the starter and run the Pixelwise audit (section 4) before delivering; fix must-fix findings against the measured tokens.

extract-taste only feeds new styles in: it does not generate pages, and it does not replace `styles/`. Page generation stays exactly as in section 2 — EGM design → answer-me-with-html primary + visual-explainer figure layer → the named style's tokens win → Goldfish + Pixelwise review. Its sibling skill refine-taste (for refining a canvas that already has a `v1.html`) is not bundled; if a canvas needs that pass, say so instead of improvising it.

## 4. Review by default

Every HTML output is reviewed three ways **before** it is delivered,
and none of the steps is optional or needs to be asked for: the
author's own polish loop, the Goldfish review from section 1 (fresh
subagent, cold read of brief + HTML + style), then the Pixelwise
audit. See `review/README.md` for the Pixelwise guide and the
anti-slop yellow-light list.

- **Polish loop (author, first):** screenshot the page screen by
  screen at full size and actually look at each shot. Write down
  the three most damaging things per screen (hierarchy, spacing,
  a component fighting the style, a yellow-light decoration),
  fix them, and screenshot again. Draft: 1 round. Final delivery:
  at least 2 rounds. Keep a `polish-log.md` next to the brief —
  round, screenshots looked at, worst-three, what changed. The
  division of labour: the polish loop catches what only the author
  staring at pixels catches; Goldfish catches what a cold reader
  misunderstands; Pixelwise measures what neither can eyeball
  (contrast, targets, token drift). A same-context polish loop is
  **not** a Goldfish review and never substitutes for one.

- **Audit:** run the Pixelwise CLI on the finished page: `npx pixelwise <file|url>`. Use `--no-ai` (fully local, deterministic rules only), `--lang zh` (Chinese report), and `--design-system` when checking the page against the tokens of the style(s) it uses (see `review/README.md` for the token setup). The CLI needs Node 22+ and a Chromium; if the browser ever needs re-downloading, use the China mirror (`PIXELWISE_DOWNLOAD_MIRROR=1`).
- **Fix:** work through the findings in severity order (must-fix first), using Pixelwise's measured values and copyable fixes. Fix values against the page's own style tokens — never invent new tokens, and never redesign the page to satisfy the audit. A finding that is a deliberate design choice is left alone and noted as such.
- **Re-check:** after fixing, run the same audit again and confirm the must-fix findings are gone and no new ones appeared. Only then deliver the page.
- **Report briefly:** when delivering, say in one or two lines what the review found and fixed (e.g. "review caught 2 contrast issues, fixed"). Do not paste the full report into chat unless the user asks.

## What lives where

```
OhMyHtml/
├── SKILL.md                  # this skill
├── README.md                 # human-facing repo index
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
│   │   ├── specimens/  # one standard specimen per style + specimens-sheet.png overview (look before picking)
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
    ├── SKILL.md              #   canvas → new styles/<name>.md (section 3.1)
    ├── LICENSE               #   (MIT, copied verbatim — do not modify)
    ├── measure.mjs           #   measure URL/image/video; check + compare
    └── canvas/               #   canvas template, copied per canvas, never edited
```

## Rules

- Styles are independent files; never bind two styles into one merged style.
- The bundled `answer-me-with-html/` is copied verbatim; do not modify its contents. Changes to the generator belong upstream, not in this repo.
- The bundled `visual-explainer/` is likewise copied verbatim (MIT, with its `LICENSE`); do not modify its contents. It assists answer-me-with-html by default (section 2.1) and takes over only when the figure IS the page (section 2.2).
- The bundled `extract-taste/` is likewise copied verbatim (MIT, with its `LICENSE`); do not modify its contents. It is the style-intake front-end only (section 3.1): reference → measured taste canvas → new independent `styles/` file. It never generates pages and never replaces `styles/`.
- EGM design and Goldfish review run by default on every new HTML page. A page is not delivered until the Goldfish round is settled and the Pixelwise audit is re-checked.
- A Goldfish review must run in a fresh context. A same-context self-review is not a Goldfish review.
- Fix against the brief and the style's own tokens. Never redesign to pass an audit.
