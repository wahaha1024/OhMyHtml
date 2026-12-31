---
name: oh-my-html
description: Build and review single-file HTML pages in the user's own styles (Linear, Apple, Notion, ObsidianUI, Liquid Glass…). 生成网页/讲解页/落地页、点名样式或混搭、logo/图标/favicon、审计重设计现有页面、去AI味、从参考图提取新样式入库时用。Designs first (EGM), generates, styles, and reviews every output by default before delivery. Not for multi-file framework apps or server templates.
---

# OhMyHtml: design, page generation, and review by default

Four parts, always in this order: **design (EGM) → generate → style → review**. Design and review are on by default, not opt-in. New styles enter only through extract-taste (section 3.1). Conflict resolution: the one precedence stack in Rules — every section below defers to it.

## 1. Design first — Elephant-Goldfish Model (EGM), default-on

Full guide: `egm/README.md`. The **Elephant** (this agent) drafts, a **Goldfish** (fresh subagent, no conversation history) reviews cold, the **user** resolves trade-offs.

- **EGM-Lite (default, every new page):** write a short brief first (`egm/page_brief_template.md`: audience/goal, key points with sources, structure, style choice, non-goals, alternatives). Mark unverified claims `[UNVERIFIED]`. **Then generate immediately — do not wait for approval** unless the brief hits a genuine fork (two viable structures/styles with different costs); ask only then. After generation, Goldfish-review the finished page: spawn one fresh subagent with **only** brief + HTML + style file(s). It reports `[P0]`–`[P3]` findings, `[✅ LGTM]` only on zero findings. Triage (`PROPOSE FIX` / `CONTEST`), fix, re-run once if any P0/P1 was fixed (cap 2 rounds).
- **Full EGM (complex only):** new style, multi-page/interactive piece, ambiguous requirements — brainstorm, design doc under `docs/designs/` approved section by section, 5-stage Goldfish review, then implement. Never force it on a small clear fix.
- **Skip, and say so:** trivial fix (typo, one token, re-render) may skip Goldfish; say so in one line at delivery. Same-context review is never a Goldfish review; if no fresh subagent can spawn, deliver labelled "Goldfish not run" instead of relabelling self-review.
- **Art direction (landing/marketing pages, in the brief):** list what only this client/product has, sketch 2–3 genuinely distinct directions and pick one deliberately (not the first generic look), state the one-sentence idea tying the product's material/story to that direction, prefer real imagery over placeholder gradients (credited/open collections), and browser-check the result at three widths (narrow/mid/wide) before delivery. (Principles paraphrased from Leonxlnx/taste-skill, MIT; principles only.)

## 2. Generate — routing first

Pick the path by request type before writing anything:

| Request | Path |
|---|---|
| Explainer/answer page from a draft （讲解页） | answer-me-with-html primary + visual-explainer figure layer (2.1) |
| Figure IS the page (diagram, state machine, diff/plan review, slides) | visual-explainer takes over as full generator (2.2) |
| Named-style landing/product page, or high-interaction page | Style starter (section 3); **hand-writing HTML/CSS/JS is allowed and expected** |
| Logo / icon / favicon / brand mark | Section 2.4, hand-written SVG variants |
| Audit / redesign / unslop existing UI | Section 4.3, edit in place |
| Add a style from a reference | Section 3.1 extract-taste intake |

The "do not hand-write" rule binds **only** the answer-me-with-html path, where you write the extended-Markdown draft and its `am` CLI owns layout. Every other path hand-writes.

**answer-me-with-html wiring (verified against its SKILL.md):** read `answer-me-with-html/SKILL.md`, write only the draft. Defaults: theme `blueprint`, colophon off, scale `1.2`. The generator has **no custom-CSS or style-token injection** (themes are blueprint/shadcn/paper or a user-made theme), raw ```html/```svg blocks embed as-is but **scripts in them do not run**, and there is no `<ve-flow>` support. So on this path: figures use `am` components (flow/state/chart/…) or a raw SVG block; anything needing script (stepper, replay, ve-flow) goes to the 2.2 takeover or a hand-written page instead. Named-style tokens and margins are applied by **post-process injection**: after every render (rendering overwrites it), inject one `<style>` before `</head>` carrying the margin override plus any named-style token overrides, and re-inject after each re-render:
  - doc: `.am-doc{max-width:1240px!important;padding:32px 16px 48px!important}`
  - sheet: `.am-sheet{max-width:1680px!important;padding:24px 16px 32px!important}`

**Margins, one口径:** generator pages use the override above (side padding 16px; the one narrow exception: under 600px reduce side padding to 12px). Hand-written/starter pages use layout-spacing margins (16 under 600px, 24 above; section 2.3). No other margin numbers anywhere.

### 2.1 visual-explainer as figure layer (assist, default)

Apply its figure-first rules to every figure/diagram/chart/number inside an explainer page. Read `visual-explainer/SKILL.md` + `references/kit.md`, `diagrams.md`, `motion.md` before drawing; the rules live there, not restated here. The load-bearing ones: one claim per figure (figcaption states it), first viewport = the answer as a picture, draw the mechanism not the name, every arrow gets a verb, every number gets a picture, state encoded in form not colour alone, headings state the takeaway. Its look rules (no Inter-only, no violet gradient, no glassmorphism…) apply **inside figures only** and yield to a named style per the Rules stack — a Raycast/Liquid Glass page keeps its glass and Inter; figure structure rules still hold.

### 2.2 visual-explainer takeover (figure IS the page)

Follow `visual-explainer/SKILL.md` end to end (`.src.html` + `data-register` + `kit.css` marker, render via `visual-explainer/kit/render.mjs`, fix every `✗`). EGM, named style, and section 4 review wrap it exactly as they wrap any output. MCP/Pi/PPTX/video parts need own setup, not default flow.

### 2.3 Layout & spacing baseline (when the style is silent)

`references/layout-spacing.md`: spacing ladder 4/8/12/16/24/32/48/64/80 (exceptions 2/20/40), breakpoint skeleton, 12-column grid 16/24 gutters, ≥44px targets, proximity/whitespace grouping. Consult when laying out, when a spacing value is not obvious, or choosing breakpoints. Not a style; does not change the style count.

### 2.4 Logo / brand mark

Follow `references/logo.md` (principles adapted from op7418/logo-generator-skill, MIT; paraphrased, no files bundled): gather name/industry/concept/preferences, ≥6 SVG variants across pattern families with one-line rationale each, one comparison page (same size/ground + favicon-scale + reversed rows), then iterate. Eight non-negotiables + pre-presentation checklist there are the quality bar. SVG is source of truth, plus PNG sizes; showcase backgrounds CSS-only, no image-generation API. Comparison/showcase page goes through section 4 review.

### 2.5 Interaction behaviour

`references/interaction.md` governs anything interactive (tabs, menus, popups, dialogs, listboxes, ratings, steppers, drag, toasts; principles adapted from Vercel Labs UI SDK, Apache-2.0, motion principles from emilkowalski/skills; paraphrased, no packages): one Tab stop per composite + arrow roving focus, modal focus trap/return, Esc closes topmost only, selection model stated per widget, keyboard alternative for every drag, live regions, motion frequency gate + easing/duration bands, reduced-motion gentler not none, ≥44px targets — vanilla JS/CSS in the single file. Appearance from style tokens; this governs behaviour only. Review checks its testing checklist.

### 2.6 Colour derivation

`references/color.md` governs deriving colours a style doesn't specify (gradients, scales, opposite-theme/muted tokens, data-viz palettes; principles adapted from gka/chroma.js, BSD; paraphrased, no code bundled): interpolate in Lab/Lch/OKLCH, never RGB or equidistant HSV; lightness monotonic, hue path deliberate, bezier-smoothed; derive by lightness steps keeping hue, then contrast-check ≥4.5:1 and delta-E neighbours. Pages use CSS native `color-mix(in oklch, …)` / `oklch()`; chroma.js is a local npx/node derivation tool only, never bundled into the single file.

### 2.7 Typography and wording

`references/typography.md` governs type setting a style leaves open (principles adapted from Cuvii's skills, cuvii.dev/skills; paraphrased): don't break phrases on wrap (nbsp, balance/pretty), spacing groups before lines (4px within / 24px between), tabular-nums for amounts, inline code ~2px smaller, letter-spacing by size, truncate paths keeping the filename, fallback metric matching (size-adjust/ascent-override) against layout shift. `references/wording.md` governs UI microcopy: buttons verb+object, errors state problem+fix, verb matches the actual operation, affirmative toggle labels, success+failure counts, visible labels (placeholder = example only), undo over confirm when reversible, status reuses the button verb.

## 3. Pick a style

**Look at specimens before picking:** `styles/assets/specimens/` + `specimens-sheet.png` overview; shortlist by eye, then read the style file(s) in full. Each style is **independent and self-contained** (own tokens/components/starter); use alone or mix two; never merge into one bound style.

**Unnamed style default:** explainer/answer pages use generator `blueprint`; landing/product pages pick from the specimens and **state the choice** in the delivery report. User can override either.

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
| Glass | `styles/glass.md` | 暖金玻璃弧光 — 近黑暖底，一道暖金弧光扫过玻璃：奶油 #F5E4D2、暖金 #E7C7A0、鼠尾草 #A1A38D，深色玻璃卡片。 |
| Grain | `styles/grain.md` | 纸纹锈弧 — 米纸底压纸纹，锈红/橄榄/深蓝三道弧带，深蓝墨衬线标题。 |
| Dither | `styles/dither.md` | 抖动点阵弧 — 奶油纸上深蓝/陶土/赭石三层圆点抖成弧，海报粗排。 |
| Halftone | `styles/halftone.md` | 半调网点弧 — 暖灰底，深绿/赭石网点逐级长大成弧，奶油卡片。 |

- **One style (default):** copy its token block (light + dark) into the page `<style>`, copy needed components, or start from its standalone starter and edit. Works without any other repo file.
- **Mix (optional, never default):** base style owns page/background/type/solid surfaces; accent style owns only explicitly assigned surfaces (e.g. floating glass), tokens namespaced (`--glass-*`), boundary stated in one sentence, no leaking into page flow. Example recipe: `styles/recipes/obsidian-plus-glass.md`.
- **Reuse as-is:** never fork/edit a style file for one page; tweak via page-local CSS override.
- **Add a style:** one self-contained `styles/<name>.md`, then update every index in the same change — table above, `README.md`, `README.en.md`, style counts, standard specimen, regenerated `specimens-sheet.png`. Not done until READMEs + specimens show it. From a reference, intake via 3.1, never eyeball tokens.

### 3.1 Adding a style from a reference — extract-taste

**Default for a shared reference/screenshot is temporary borrowing** (use it for this page, say so); intake below runs only when the user says add/save/入库 a style. Read `extract-taste/SKILL.md`; flow: measure (`node extract-taste/measure.mjs`, Node 18+ + Chromium; without them eyeball and mark `≈`) → taste canvas (4–12 role-named `:root` values, 3–6 rules, 6–14 pieces incl. Application piece validating generalization; run its check/compare) → convert to `styles/<name>.md` in existing shape (measured beats eyeballed, `≈` kept, unseen opposite theme labelled adapted, never copy source logo/photos/font files) → index everywhere (section 3) → Pixelwise QA the starter (4.4). Canvas is working material, stays out of `styles/`. Sibling refine-taste is not bundled; say so instead of improvising. **From an existing codebase** (principles adapted from google-labs-code/stitch-skills extract-design-md; paraphrased): scan components + style files for repeated tokens/rules, list one-off exceptions separately instead of averaging them in, then output the same `styles/<name>.md` shape and indexing — code intake complements extract-taste's visual intake, same destination. **Both tracks share one output schema:** every section of the style file gets filled from either source; what a source cannot see is marked `≈`/to-verify, never silently invented — code lacks visual hierarchy (weight, rhythm, signature moment), visual reference lacks component states (hover/focus/disabled/error).

## 4. Review by default — fixed order

Every HTML output, before delivery, in this order:
1. **Deslop + polish loop (author)** — 4.1.
2. **Deterministic fixes** — Pixelwise (4.4) + Impeccable detect (4.2); fix measured findings against the page's own tokens.
3. **Goldfish cold read** — section 1.
4. **Impeccable critique ranking** — only multi-round/large work, to order competing fixes (4.2).

- **Polish loop:** screenshot screen by screen at full size, actually look; write the three most damaging things per screen, fix, re-screenshot. Draft 1 round, final ≥2. Keep `polish-log.md` beside the brief. Polish catches pixel problems, deterministic tools measure, Goldfish catches cold-reader misunderstanding; none substitutes another. See `review/README.md` for yellow lights, the pattern-evidence habit, and the finish gate (four states, real content, one winning element).

### 4.1 Deslop pass (author, inside polish loop)

Walk the page section by section against `references/deslop.md` (principles adapted from gwevans/skills deslop-ui, MIT; paraphrased, no files bundled): words earn their place, less interface, layout groups by meaning, predictable behaviour, consistency over novelty, leave no debris. Fix by removing/simplifying. Chinese long-form prose additionally follows `references/chinese-prose.md` (principles adapted from larashero3-dotcom/lieflat-less-ai-tone, **CC BY-NC 4.0, noncommercial** — remove that reference if this repo ever commercializes; Chinese prose only, not code/labels/short strings).

### 4.2 Impeccable check (external local skill, not bundled)

Installed at `~/workspace/custom-skills/impeccable/`, called in place, never copied in. `npx impeccable detect <file|url>` is the deterministic gate (step 2 above; CLI only, no design hook; unavailable → say so, never fake). `critique` ranking + `audit` (a11y/perf/responsive gaps) only at step 4 / when ordering matters; replaces neither Goldfish nor Pixelwise. Steer words from the user (bolder/quieter/distill/polish/harden/clarify/typeset/layout/animate/delight/colorize/adapt/optimize/onboard) load the matching playbook, one move on the named target. Its `DESIGN.md`/`PRODUCT.md` never override `styles/`. Do not enable its telemetry (`IMPECCABLE_NO_STALENESS_CHECK=1` silences staleness check).

### 4.3 Redesign audit (existing UI/page, on request)

Follow redesign-audit mode in `review/README.md`: inventory first (components/colours/states/hierarchy/arbitrary values), Norman/Krug questions (affordance, feedback, constraints, mapping, conceptual model, don't-make-me-think) plus Apple eight-principle lens (purpose/agency/responsibility/familiarity/flexibility/simplicity/craft/delight), findings grouped consistency / system strength / usability / editing-deletion, each finding What / Why (rule cited by name+source) / Fix (values in page's own stack), deliverable = before/after rationale per major change + updated specs as values + explicit deletion list and kept list; improvement path aligns to an existing named style's tokens first (fresh token plan only if none fits), critiques against generic defaults, sequences accessibility → structure → polish. Cross-reference baselines instead of restating. Delete aggressively; result should feel inevitable; redesigned page still passes the full section 4 order. (Principles adapted from a public UI-audit prompt pattern, Norman/Krug, and dickwu/apple-design-skill MIT with Apple HIG paraphrased; principles only.)

### 4.4 Pixelwise audit (deterministic, step 2)

- **Audit:** `npx pixelwise <file|url>` with `--no-ai`, `--lang zh`, and `--design-system` when checking against the style's tokens (setup in `review/README.md`). Needs Node 22+ + Chromium; browser re-download via China mirror `PIXELWISE_DOWNLOAD_MIRROR=1`. **If Node/Chromium unavailable: label "Pixelwise not run" in the delivery report — never fake results.**
- **Fix:** severity order, measured values, against the page's own tokens; never invent tokens, never redesign to pass. Deliberate design choice → leave, note it.
- **Re-check:** same audit again; must-fix gone, no new findings, then deliver.

### Delivery report (every delivery, brief)

State: what was built + path; route + style chosen (and why if unnamed); checks run with results in one or two lines each (deslop/polish rounds, Pixelwise, Impeccable detect, Goldfish verdict); anything **not run, labelled** with reason; open items needing user decision. Never paste full reports unless asked.

## 5. Defaults & degradation

| Situation | Default |
|---|---|
| EGM-Lite brief done | Generate immediately; ask only at a genuine fork |
| Reference/screenshot shared | Temporary borrowing;入库 only on explicit add/save |
| Unnamed style | Explainer → blueprint; landing/product → pick from specimens, state it |
| Goldfish cannot spawn | Deliver labelled "Goldfish not run"; never relabel self-review |
| Pixelwise unavailable | Label not run (4.4); other checks still run |
| Impeccable CLI unavailable | Say so one line; never fake detect |
| extract-taste measure unavailable | Eyeball, mark `≈` (3.1) |
| Output path | User-named path, else workspace page file beside brief; state path in report |
| Language | Follow the user's language for page and report |
| Completion | Section 4 order settled + delivery report; not before |

## What lives where

```
OhMyHtml/
├── SKILL.md                  # this skill
├── README.md / README.en.md  # human-facing index (style table mirrors section 3)
├── egm/                      # EGM guide + page brief template (section 1)
├── styles/                   # independent styles + assets/specimens + recipes/
├── review/README.md          # yellow lights, Pixelwise guide, redesign audit (4.3)
├── references/               # layout-spacing (2.3) · logo (2.4) · interaction (2.5) · color (2.6) · typography+wording (2.7)
│                             # deslop (4.1) · chinese-prose (4.1, CC BY-NC)
├── answer-me-with-html/      # primary generator, verbatim — do not modify
├── visual-explainer/         # figure layer / takeover, verbatim MIT — do not modify
└── extract-taste/            # style intake, verbatim MIT — do not modify
```

## Rules

- **Precedence stack (the only one; sections defer here):** user instruction → named style tokens / project design rules → delivery hard constraints (≥44px targets, contrast floor — unless a named style deliberately prescribes otherwise, stated as a style choice) → figure-internal structure rules (visual-explainer, inside figures only) → interaction + layout-spacing baselines → deslop / Impeccable / Pixelwise suggestions → generator defaults.
- Styles are independent files; never bind two into one merged style; never edit a style file for one page.
- Bundled `answer-me-with-html/`, `visual-explainer/`, `extract-taste/` are verbatim; do not modify. Generator changes belong upstream.
- Principles-only absorptions (deslop MIT, chinese-prose CC BY-NC 4.0 noncommercial, interaction Apache-2.0, logo MIT, color BSD (chroma.js), redesign audit, Emil motion, taste-skill MIT art direction, ThinkUI evidence habit — its paid MCP not adopted) are paraphrased with credit, no bundled files/scripts/packages/API config.
- Impeccable is external, called in place, never bundled; its context files never override `styles/`; telemetry stays off.
- EGM + section 4 review run by default; a page is not delivered until the review order is settled and not-run checks are labelled.
- Goldfish must be fresh-context. Fix against brief + style tokens; never redesign to pass an audit.
- Spacing from the ladder or the style's own tokens, never arbitrary px; same-group same spacing; narrowing steps down the ladder.
- Ask before committing/pushing repo changes; prepare and verify first.
