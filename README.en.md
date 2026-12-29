[中文 README →](README.md) · 🌐 **English**

# OhMyHtml

> *"Design first, generate second, review before it ships."* 「先设计，再生成，审完才交付。」

**Say one sentence to your agent, get back a one-page HTML explainer you can ship as-is.**

Generic AI-generated pages all look alike: purple gradient, three cards, fake 01/02/03 numbering, same face whatever the topic. OhMyHtml works the other way — every page starts from a short design brief, wears one of 13 independent, faithfully reusable named styles, and passes a quadruple review before delivery: the author re-reads full-size screenshots screen by screen, a "goldfish" subagent with no conversation history reads it cold, Pixelwise measures contrast, type sizes, and token consistency, and Impeccable runs a deterministic slop detector. Not "pretty good for AI" — designed-looking.

![13 styles at a glance](styles/assets/specimens/specimens-sheet.png)

▲ The same sample page (nav / headline / body / stat cards / button) rendered in each style's own tokens. Pick a style by looking at the picture first, then read the style file — names alone produce the average impression.

[Install](#install) · [Prompts](#say-this) · [What it does](#what-it-does) · [13 styles](#13-styles) · [How it works](#how-it-works) · [Limitations](#limitations)

> 🆕 **Latest**: every style now has a standard specimen plus one overview sheet, so style choice starts from pictures; the review checklist gained an anti-slop "yellow lights" group (eyebrow micro-labels, fake numbering, single-word recolouring, button tail arrows, and a self-check against the warm-cream + serif + terracotta default look); the workflow gained an author polish loop (screenshot each screen, name the three worst things, fix, re-shoot); the brief template gained five form questions and a product-facts check; each style header now notes temperature, best medium, pure-HTML fidelity, and Chinese-typesetting cautions.

---

## Install

```bash
npx skills add wahaha1024/OhMyHtml
```

Works in any agent that supports skills — Claude Code, Codex, Cursor, and friends.

> **Self-check after installing**: this skill is more than one `SKILL.md` — the six subdirectories `styles/`, `egm/`, `review/`, `answer-me-with-html/`, `visual-explainer/`, and `extract-taste/` are all required. Check the install directory, and confirm the agent can see the skill (in Claude Code: `/skills`). If only `SKILL.md` landed, your `skills` CLI is probably too old — upgrade and reinstall:
>
> ```bash
> npx skills@latest add wahaha1024/OhMyHtml
> ```

### git clone fallback

```bash
# Claude Code (global; for one project, clone into that repo's .claude/skills/oh-my-html)
git clone https://github.com/wahaha1024/OhMyHtml.git ~/.claude/skills/oh-my-html

# Codex (newer versions also read ~/.agents/skills/oh-my-html if this path doesn't load)
git clone https://github.com/wahaha1024/OhMyHtml.git ~/.codex/skills/oh-my-html
```

The folder name is the skill name; restart the agent after cloning. Muse loads this repo from its workspace directly, no separate install.

### Update

```bash
npx skills update oh-my-html                 # npx install
cd ~/.claude/skills/oh-my-html && git pull   # clone install
```

## Say this

Once installed, just talk. Copy-paste starters:

```
"Make a one-page explainer on compound interest in the Linear style, with figures"
"I like the look of this screenshot — extract it into a new style for the library" (attach image or link)
"Review this HTML page, name the three worst things, and fix them"
"Typeset these meeting notes as one page in the Notion style, key points first"
```

No buttons, no panel. Name the topic and a style if you have one in mind (blueprint is the default); design, generation, and review run themselves.

## What it does

| Capability | Deliverable | When / typical time |
|---|---|---|
| Explainer page | Single HTML page, first viewport = the answer, figures with claim captions | Explaining a concept, proposal, or post-mortem; 10–20 min |
| Figure-is-the-page | Diagram / state machine / diff review / slide deck generated whole | Mechanism diagrams, flows, review material; 10–20 min |
| 13 named styles | Independent style files: tokens + components + starter | Faithful reuse across projects; 1 min to pick from the sheet |
| Style mixing | Base style owns the page + accent style owns floaters | E.g. ObsidianUI page + Liquid Glass overlays |
| Style intake | Reference image/link → measured → new independent style | Keeping a look you liked; 15–30 min |
| Quadruple review | Polish loop + goldfish cold read + Pixelwise measurements + Impeccable detector | On by default for every page; 3–5 min |

## 13 styles

| Style | Specimen | One line |
|---|---|---|
| ObsidianUI | [img](styles/assets/specimens/obsidian-ui.png) · [file](styles/obsidian-ui.md) | Monochrome and precise: no brand hue, pure-black dark mode, hairline 1px borders, Inter + Inter Tight |
| Liquid Glass | [img](styles/assets/specimens/liquid-glass.png) · [file](styles/liquid-glass.md) | Frosted-glass material for floating surfaces: dialogs, popovers, toasts, floating nav — blur + tint, large radii, spring motion |
| Linear | [img](styles/assets/specimens/linear.png) · [file](styles/linear.md) | 精密暗黑派 — obsidian dark #08090A, 1px glow hairlines, zero shadow, Inter + Geist Mono, accent #5E6AD2 |
| Vercel | [img](styles/assets/specimens/vercel.png) · [file](styles/vercel.md) | 极致黑白派 — absolute black #000000, hairline grey rules + crosshairs, Geist, inverted primary button |
| Stripe | [img](styles/assets/specimens/stripe.png) · [file](styles/stripe.md) | 金融精密派 — ice-blue #F6F9FC, vertical grid lines + slanted violet-cyan gradient, Plus Jakarta Sans, #635BFF |
| Notion | [img](styles/assets/specimens/notion.png) · [file](styles/notion.md) | 温润文档派 — pure white + warm-grey callouts, Inter + Newsreader serif headlines, softened borders |
| Apple | [img](styles/assets/specimens/apple.png) · [file](styles/apple.md) | 光感留白派 — gallery grey #F5F5F7, 20px-radius Bento cards, SF Pro, pill buttons #0071E3 |
| Teenage Engineering | [img](styles/assets/specimens/teenage-engineering.png) · [file](styles/teenage-engineering.md) | 工业硬件派 — anodised warm grey, black OLED strip + round knobs, monospace caps everywhere, industrial orange #FF4F00 |
| Raycast | [img](styles/assets/specimens/raycast.png) · [file](styles/raycast.md) | 效率毛玻璃派 — deep charcoal #111113 + coral glow, dark translucent glass command palette |
| Nothing | [img](styles/assets/specimens/nothing.png) · [file](styles/nothing.md) | 点阵机械派 — matte black + dot grid, pixel dot-matrix type, black/white plus signal red #D71921 only |
| Arc | [img](styles/assets/specimens/arc.png) · [file](styles/arc.md) | 情绪色彩派 — mist-violet / powder-blue gradient frame, floating white viewport, accent #4C5BFF |
| Swiss & Braun | [img](styles/assets/specimens/swiss-braun.png) · [file](styles/swiss-braun.md) | 功能主义极简 — archive cream #F4F3EE, 1px ink grid, Helvetica, signal red #E60012 |
| One-Bit Pixel | [img](styles/assets/specimens/one-bit-pixel.png) · [file](styles/one-bit-pixel.md) | 1-bit black-and-white pixel: zero colour, zero radius, dither patterns instead of grey, inverted interaction, stepped motion |

Each style is **independent and self-contained**: one file with its own tokens, components, and starter template — take it alone and it works. Mixing is optional, never the default, and styles are **never merged** into one bound style.

Layout/spacing a style does not specify (spacing ladder, grid, breakpoints, hit targets) follows [references/layout-spacing.md](references/layout-spacing.md): a baseline distilled from six official design systems (Apple HIG / Material 3 / Fluent 2 / Carbon / Atlassian / Ant Design). Not a new style; style tokens win over it.

### Use a single style on its own

1. Open the style's file.
2. Copy its token block (light + dark) into your page's `<style>`.
3. Copy the component classes you need (buttons, cards, dialog, …).
4. Or start from its standalone starter template (a complete demo page) and edit that.

Each style file works without any other file in this repo. Don't import a second style unless you actually want to mix.

### Mix styles (optional)

1. Pick the **base style** — it owns the page (background, typography, solid surfaces, buttons in flow).
2. Pick the **accent style** — it owns only the surfaces you explicitly give it (e.g. floating glass panels), using its own tokens.
3. Keep both token blocks, namespaced so they don't collide (accent tokens already carry distinct prefixes, e.g. `--glass-*`).
4. State the boundary in one sentence — which surfaces belong to which style — and don't let the accent leak into the page flow.

One example recipe (not the default): [styles/recipes/obsidian-plus-glass.md](styles/recipes/obsidian-plus-glass.md) — ObsidianUI as the page, Liquid Glass for floating surfaces.

## How it works

Once installed, the agent runs this by default:

1. **Design first** (EGM, the Elephant–Goldfish Model, default-on): a short page brief — audience and goal, key points with sources, structure, style choice, non-goals — plus five form questions (narrative role / audience distance / visual temperature / capacity / visual motif) and a facts check (products, versions, specs verified before they're written). See [egm/README.md](egm/README.md).
2. **Generate**: the bundled `answer-me-with-html` is the primary generator (you write the content draft; its `am` CLI handles layout, colour, dark mode, diagrams), with `visual-explainer` as the figure layer — one claim per figure, first viewport = the answer, verbs on arrows, a picture for every number. When the figure IS the page (diagram, state machine, diff review, slides), `visual-explainer` generates the whole page.
3. **Style it**: one of the 13, or a mix per the recipes. Look at the [overview sheet](styles/assets/specimens/specimens-sheet.png) before choosing.
4. **Quadruple review** (default-on): the author's polish loop (full-size screenshots, three worst things, fix, re-shoot), which includes a deslop pass — walk the page section by section and remove unneeded copy, borders, KPI tiles, and decoration (checklist in `SKILL.md` section 4.1; principles adapted from gwevans/skills' deslop-ui, MIT, principles only, no bundled files; the named style and project rules win); a goldfish cold read by a fresh subagent that sees only the brief, the HTML, and the style file(s); a Pixelwise audit of the deterministic rules (contrast, type sizes, token consistency); and an Impeccable check — an external local skill (`~/workspace/custom-skills/impeccable/`, not bundled in this repo) run as `npx impeccable detect` for a 63-rule deterministic slop gate, with critique scoring to order fixes, audit for accessibility/performance/responsive gaps, and steer vocabulary (bolder/quieter/distill…) as revision language (the named style and project rules win; its DESIGN.md never overrides styles/; if the CLI is unavailable, say so instead of faking a run). Taste-level template decoration — fake numbering, single-word recolouring, tail arrows — is caught by the anti-slop yellow-lights list and fixed by removing decoration, not inventing tokens. See [review/README.md](review/README.md).

```bash
npx pixelwise <file|url> --no-ai --lang zh   # local Pixelwise audit; --design-system checks against style tokens
```

Complex work (new style, multi-page/interactive, ambiguous requirements) runs the full EGM loop: brainstorm → design doc → five-stage goldfish review → resolve → implement.

Notes: the goldfish read needs a harness that can spawn a fresh subagent (Claude Code's Task tool, Codex subagents); if it can't, the skill says so instead of relabelling a self-review. Pixelwise needs Node 22+ and a Chromium.

## Add a new style

Give it a visual reference (URL, image, video, app, screenshot): the bundled `extract-taste` measures it into a taste canvas (4–12 role-named `:root` values, 3–6 numbered rules, 6–14 element pieces; the Application piece validates the style generalises), runs its check and side-by-side compare, then converts the canvas into an independent `styles/<name>.md`. Measured values beat eyeballed ones; eyeballed values stay marked `≈`; never copy the source's logo, photos, or font files — the reference image is kept only as an asset under `styles/assets/<style-name>/`.

Convention — one self-contained file per style:

1. Create `<style-name>.md` in `styles/`.
2. Self-contained: its own tokens (light + dark), concrete CSS components, standalone starter template, no dependency on any other style.
3. Header in the same shape as the existing styles: one-line standalone note, source link, the look in a few sentences, then tokens, typography, components, dark/light handling, Do/Don't, starter, checklist — plus temperature / best medium / fidelity / Chinese-typesetting notes.
4. Add a row to the style table above and to `SKILL.md`, render a specimen into `styles/assets/specimens/`, and refresh the overview sheet.
5. If it mixes well with an existing style, you may add a recipe under `styles/recipes/` — labelled optional, never default; recipes reference style files, they don't duplicate tokens.
6. Render the starter and run the Pixelwise audit before delivering the new style.

## Limitations

- **A personal toolkit**: the 13 styles are the author's own taste, not a general design system. If they don't fit yours, extract your own with extract-taste.
- **Styles stay independent**: deliberate — faithful reuse over one-click reskinning; mixing means drawing the boundary by hand.
- **Default-on review costs time**: a few extra minutes and one subagent round per page. Say so if you're in a hurry, but it doesn't skip by default.
- **Specimens are approximations**: one sample page in each style's tokens, fonts falling back locally — a shortlist for choosing by eye, not a substitute for reading the style file.
- **Fidelity has a ceiling**: pure HTML/CSS lands around 85–95% of the original brands (noted in each style header); fonts are mostly open-source substitutes, no WebGL-grade effects.
- The bundled `answer-me-with-html/`, `visual-explainer/`, and `extract-taste/` are verbatim sub-skills (the latter two MIT — see their `LICENSE` files). Don't edit them directly.

## Repository structure

```
OhMyHtml/
├── SKILL.md                  # the skill (design → generate → style → review)
├── README.md / README.en.md  # this index (中文 / English)
├── egm/
│   ├── README.md             # EGM: default-on design + goldfish review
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
│   │   ├── specimens/        # one standard specimen per style + overview sheet
│   │   ├── 10-styles/        # reference images 01–10
│   │   └── one-bit-pixel/    # reference screenshots, light + dark
│   └── recipes/
│       └── obsidian-plus-glass.md  # optional: Obsidian page + glass floaters
├── review/
│   └── README.md             # quadruple-review guide (polish / goldfish / Pixelwise / Impeccable / yellow lights)
├── answer-me-with-html/      # primary generator: explainer pages (do not modify)
├── visual-explainer/         # figure layer; whole-page when the figure IS the page (MIT, do not modify)
└── extract-taste/            # style intake: reference → measure → new style (MIT, do not modify)
```
