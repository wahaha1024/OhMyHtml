<div align="center">

# OhMyHtml

> *"Design first, generate second, review before it ships."* 「先设计，再生成，审完才交付。」

**Say one sentence to your agent, get back a one-page HTML explainer you can ship as-is.**

[![GitHub stars](https://img.shields.io/github/stars/wahaha1024/OhMyHtml?style=flat-square)](https://github.com/wahaha1024/OhMyHtml/stargazers)
[![Styles](https://img.shields.io/badge/styles-17%20%26%20growing-111111?style=flat-square)](#17-styles)
[![Skills CLI](https://img.shields.io/badge/install-npx%20skills%20add-2563EB?style=flat-square)](#install)
[![Agents](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Codex%20%7C%20Cursor-0F172A?style=flat-square)](#install)

[中文 README →](README.md) · 🌐 **English**

[Styles](#17-styles) · [Why OhMyHtml](#why-ohmyhtml) · [Install](#install) · [Prompts](#say-this) · [How it works](#how-it-works) · [Add a style](#ongoing-curation--adding-a-style) · [Limitations](#limitations)

</div>

---

![17 styles at a glance](styles/assets/specimens/specimens-sheet.png)

▲ The same sample page (nav / headline / body / stat cards / button) rendered in each style's own tokens. Pick a style by looking at the picture first, then read the style file — names alone produce the average impression.

> 🆕 **Latest**: added four palette styles — Glass / Grain / Dither / Halftone (warm-gold arc, paper-grain rust arc, dither dots, halftone screen); previously added a six-system [layout & spacing baseline](references/layout-spacing.md) (Apple HIG / Material 3 / Fluent 2 / Carbon / Atlassian / Ant Design); added an author polish loop with a deslop pass and an Impeccable deterministic slop gate; enriched `styles/apple.md` with Apple HIG principles; all 17 styles ship with standard specimens and one overview sheet.

## Why OhMyHtml

Generic AI-generated pages all look alike: purple gradients, three cards, fake `01/02/03` numbering, same face whatever the topic. OhMyHtml turns design, style selection, and QA review into the default pipeline instead of a roll of the dice.

| Dimension | Raw AI HTML output | OhMyHtml |
|---|---|---|
| Design step | Jumps straight into markup | **EGM on by default**: writes a short page brief first (audience, sourced points, structure, 5 form questions, facts check) |
| Visual system | Random gradients & generic cards | **17 independent named styles** (and growing), each with light/dark tokens, components, and a starter template |
| Layout & spacing | Arbitrary pixel values | Shared [layout & spacing baseline](references/layout-spacing.md) distilled from 6 official design systems (style tokens win) |
| Diagrams | Wall of text or static boxes | Bundled `visual-explainer` figure layer: one claim per figure, first viewport = the answer, verbs on arrows |
| Quality gate | Ships as-is | **Quadruple review on by default**: polish loop (with deslop) → goldfish cold read → Pixelwise audit → Impeccable detector |

## Install

```bash
npx skills add wahaha1024/OhMyHtml
```

Works in any agent that supports skills — Claude Code, Codex, Cursor, and friends.

> **Self-check after installing**: this skill requires all 7 subdirectories — `styles/`, `egm/`, `review/`, `references/`, `answer-me-with-html/`, `visual-explainer/`, and `extract-taste/`. Check the install directory and confirm the agent sees `oh-my-html` (in Claude Code: `/skills`). If only `SKILL.md` landed, upgrade the CLI and reinstall:
>
> ```bash
> npx skills@latest add wahaha1024/OhMyHtml
> ```

### git clone fallback

```bash
# Claude Code (global; for one project, clone into that repo's .claude/skills/oh-my-html)
git clone https://github.com/wahaha1024/OhMyHtml.git ~/.claude/skills/oh-my-html

# Codex (newer versions also read ~/.agents/skills/oh-my-html)
git clone https://github.com/wahaha1024/OhMyHtml.git ~/.codex/skills/oh-my-html
```

The folder name is the skill name; restart the agent after cloning.

### Update

```bash
npx skills update oh-my-html                 # npx install
cd ~/.claude/skills/oh-my-html && git pull   # clone install
```

## Say this

Once installed, just talk. Copy-paste starters:

```text
Make a one-page explainer on compound interest in the Linear style, with figures
I like the look of this screenshot — extract it into a new style for the library (attach image or link)
Review this HTML page, name the three worst things, and fix them
Typeset these meeting notes as one page in the Notion style, key points first
```

No buttons, no settings panel. Name the topic and a style if you have one in mind (`blueprint` is the default); design, generation, and review run themselves.

## What it does

| Capability | Deliverable | When / typical time |
|---|---|---|
| Explainer page | Single HTML page, first viewport = the answer, figures with claim captions | Explaining a concept, proposal, or post-mortem; 10–20 min |
| Figure-is-the-page | Diagram / state machine / diff review / slide deck generated whole | Architecture notes, flows, review material; 10–20 min |
| 17 named styles | Self-contained style files (tokens + components + starter) | Faithful reuse across projects; 1 min to pick from the sheet |
| Style mixing | Base style owns the page + accent style owns floaters | E.g. ObsidianUI page + Liquid Glass overlays |
| Style intake | Reference image/link → measured → new independent style | Keeping great UI designs in the library; 15–30 min |
| Quadruple review | Polish loop (with deslop) + goldfish cold read + Pixelwise + Impeccable | On by default for every page; 3–5 min |

## 17 styles

This repository is **continuously updated with new, battle-tested UI styles**. Each style is one self-contained file with its own light/dark tokens, component CSS, and starter template — no dependency on any other style file.

| Style | Specimen & File | Temperature | Best medium | Pure-HTML fidelity | One line |
|---|---|---|---|---|---|
| ObsidianUI | [img](styles/assets/specimens/obsidian-ui.png) · [file](styles/obsidian-ui.md) | Quiet | Dashboards, docs, admin | ≈95% | Monochrome precision: no brand hue, pure-black dark mode, 1px hairline borders |
| Liquid Glass | [img](styles/assets/specimens/liquid-glass.png) · [file](styles/liquid-glass.md) | Neutral | Floating overlays (not whole pages) | ≈90% | Frosted-glass pane: blur + tint, large radii, spring motion |
| Linear | [img](styles/assets/specimens/linear.png) · [file](styles/linear.md) | Quiet | Dev tools, dense data pages | ≈95% | Obsidian dark `#08090A`, 1px glow hairlines, accent `#5E6AD2` |
| Vercel | [img](styles/assets/specimens/vercel.png) · [file](styles/vercel.md) | Quiet | Dev tools, deploy/log pages | ≈95% | Pure black `#000000`, hairline grey rules + crosshairs, inverted primary button |
| Stripe | [img](styles/assets/specimens/stripe.png) · [file](styles/stripe.md) | Neutral | Finance/data explainers, pricing | ≈90% | Ice-blue `#F6F9FC`, vertical grid lines + slanted violet-cyan gradient |
| Notion | [img](styles/assets/specimens/notion.png) · [file](styles/notion.md) | Quiet | Long-form explainers, docs, notes | ≈95% | Pure white + warm-grey callouts, Inter + serif headlines, softened borders |
| Apple | [img](styles/assets/specimens/apple.png) · [file](styles/apple.md) | Quiet | Product pages, Bento overviews | ≈95% | Gallery grey `#F5F5F7`, 20px Bento cards, pill buttons `#0071E3` |
| Teenage Engineering | [img](styles/assets/specimens/teenage-engineering.png) · [file](styles/teenage-engineering.md) | Bold | Hardware/music, panel pages | ≈85% | Anodised warm grey, OLED strip + knobs, industrial orange `#FF4F00` |
| Raycast | [img](styles/assets/specimens/raycast.png) · [file](styles/raycast.md) | Neutral | Command palettes, productivity tools | ≈90% | Deep charcoal `#111113` + coral glow, dark translucent glass panels |
| Nothing | [img](styles/assets/specimens/nothing.png) · [file](styles/nothing.md) | Bold | Hardware showcases, dashboards | ≈85% | Matte black + dot grid, pixel dot-matrix type, signal red `#D71921` only |
| Arc | [img](styles/assets/specimens/arc.png) · [file](styles/arc.md) | Neutral | Personal tools, app shells | ≈90% | Mist-violet / powder-blue gradient frame, floating white viewport, `#4C5BFF` |
| Swiss & Braun | [img](styles/assets/specimens/swiss-braun.png) · [file](styles/swiss-braun.md) | Neutral | Infographics, strict grid pages | ≈95% | Archive cream `#F4F3EE`, 1px ink grid, Helvetica, signal red |
| One-Bit Pixel | [img](styles/assets/specimens/one-bit-pixel.png) · [file](styles/one-bit-pixel.md) | Bold | Personal sites, indexes, timelines | ≈90% | 1-bit black-and-white pixel: zero radius, dither instead of grey, inverted hover |
| Glass | [img](styles/assets/specimens/glass.png) · [file](styles/glass.md) | Quiet | Product heroes, launch pages | ≈90% | Near-black warm ground, one warm-gold arc sweep, cream + sage |
| Grain | [img](styles/assets/specimens/grain.png) · [file](styles/grain.md) | Neutral | Editorial explainers, brand pages | ≈90% | Warm paper grain, rust/olive/navy arc bands, serif display |
| Dither | [img](styles/assets/specimens/dither.png) · [file](styles/dither.md) | Bold | Poster explainers, launch pages | ≈90% | Cream paper, navy/terracotta/ochre dither-dot arc, poster grotesk |
| Halftone | [img](styles/assets/specimens/halftone.png) · [file](styles/halftone.md) | Neutral | Brand pages, exhibition pages | ≈90% | Warm grey, deep-green/ochre halftone dot arc, cream cards |

> Layout/spacing values a style leaves unspecified (spacing ladder, grid, breakpoints, hit targets) follow [references/layout-spacing.md](references/layout-spacing.md); style tokens always take precedence.

Logo / icon / favicon / brand-mark requests follow [references/logo.md](references/logo.md): at least 6 SVG variants across pattern families on one comparison page, eight non-negotiables (1–2 core elements, ≥40% negative space, proportions on a 100×100 scale, one-colour restraint, one focal point…), a pattern-to-meaning table, and 12 CSS showcase backgrounds (principles adapted from op7418/logo-generator-skill, MIT, principles only — no bundled files, no image-generation API; a named style's tokens govern colour and type).

Pages with interactive components (tabs, menus, popups, dialogs, ratings, steppers, drag-reorder…) follow [references/interaction.md](references/interaction.md): components are composed from behaviour pieces (focus, keyboard, selection, popup, dismissal, ARIA) in vanilla JS/CSS in the single file — one Tab stop per composite with arrow-key roving focus, modal focus trap and return, Esc closes the topmost layer only, selection model stated per widget, keyboard alternative for every drag, live regions for async feedback (principles adapted from Vercel Labs UI SDK, Apache-2.0, principles only — no packages installed; appearance still belongs to style tokens).

Chinese long-form prose on the page follows [references/chinese-prose.md](references/chinese-prose.md) for AI-tone removal: edit only corpus-significant signals (antithesis framing, synonym rotation, over-fragmented sections, conclusion-announcing colons, over-smooth transitions…), never the rejected list (blacklist words, 首先/其次 connectors, 这意味着 restatement); minimal change, information conservation, no manufactured rhythm (principles adapted from larashero3-dotcom/lieflat-less-ai-tone, **CC BY-NC 4.0, noncommercial**, principles only — no bundled files; remove before any commercial use).

### Use a single style on its own

1. Open the style's file under `styles/`;
2. Copy its light/dark token block into your page's `<style>`;
3. Copy the component classes you need, or start from its standalone starter template.

### Mix styles (optional, never the default)

1. Pick a **base style** to own the page (background, typography, solid surfaces, buttons in flow);
2. Pick an **accent style** to own only the surfaces you assign to it (e.g. floating glass panels);
3. Keep both token blocks with non-colliding namespaces (e.g. `--glass-*`);
4. State the boundary in one sentence so the accent style never leaks into page flow.

Example recipe: [styles/recipes/obsidian-plus-glass.md](styles/recipes/obsidian-plus-glass.md) (ObsidianUI page + Liquid Glass overlays).

## How it works

```text
EGM page brief → generate (answer-me-with-html + visual-explainer) → apply styles/ → quadruple review → ship
```

1. **Design first (EGM, default-on)**: writes a short page brief — audience and goal, key points with sources, structure, style choice, non-goals, five form questions (narrative role / audience distance / visual temperature / capacity / visual motif), and a facts check. See [egm/README.md](egm/README.md).
2. **Generate**: bundled `answer-me-with-html` is the primary generator, with `visual-explainer` as the figure layer (one claim per figure, first viewport = the answer, verbs on arrows, a picture for every number). When the figure IS the page (diagram, state machine, diff review, slides), `visual-explainer` generates the whole page.
3. **Style it**: pick from the [overview sheet](styles/assets/specimens/specimens-sheet.png) first, then read the full style file.
4. **Quadruple review (default-on)**:
   - **Author polish loop + deslop pass**: full-size screenshots, name and fix the three worst issues per screen, and remove unnecessary copy, borders, KPI tiles, and decoration (`SKILL.md` section 4.1).
   - **Goldfish cold read**: a fresh subagent with zero conversation history reads only the brief, HTML, and style file(s), reporting `[P0]`–`[P3]` findings.
   - **Pixelwise audit**: local deterministic checks for contrast, type sizes, hit targets, and token drift.
   - **Impeccable check**: external local skill (`~/workspace/custom-skills/impeccable/`, not bundled) run as `npx impeccable detect` for a 63-rule deterministic slop gate; if unavailable, the agent says so instead of faking a run.

```bash
npx pixelwise <file|url> --no-ai --lang zh   # local audit; add --design-system to check style tokens
```

Complex work (new style, multi-page/interactive, ambiguous requirements) runs the full EGM loop: brainstorm → design doc → five-stage goldfish review → resolve → implement.

> Requirements: goldfish cold read requires a harness that can spawn a fresh subagent (e.g. Claude Code's Task tool or Codex subagents). Pixelwise requires Node 22+ and Chromium.

## Ongoing curation & adding a style

This library keeps growing as new great UI designs are discovered. Feel free to open an Issue with a design reference you want added, or submit a PR following the 4-step workflow:

1. **Measure the reference**: run the bundled `extract-taste` on a URL, image, or video to build a taste canvas (4–12 role-named `:root` values, 3–6 numbered rules, 6–14 element pieces including an Application piece). Measured values beat eyeballed ones (keep `≈` on eyeballed values); never copy logos, photos, or font files.
2. **Write one self-contained file**: create `styles/<style-name>.md` with light/dark tokens, component CSS, standalone starter template, metadata header (temperature / best medium / fidelity / Chinese-typesetting notes), and checklist.
3. **Sync indexes & specimens**: add a row to `README.md`, `README.en.md`, and `SKILL.md`, update the style count, render a specimen into `styles/assets/specimens/`, and regenerate `specimens-sheet.png`.
4. **QA the starter**: render the starter and pass the Pixelwise audit. If it pairs well with an existing style, optionally add a recipe under `styles/recipes/`.

## Limitations

- **A curated personal library**: built around practical styles the author keeps using, not a universal design system — use `extract-taste` to add your own.
- **Styles stay independent**: deliberate trade-off favouring faithful reuse over one-click reskinning; mixing requires an explicit boundary.
- **Default-on review costs time**: a few extra minutes and one subagent round per page; ask to skip when you are in a hurry.
- **Specimens are approximations**: intended for quick visual shortlisting, not a substitute for reading the style file.
- **Pure-HTML fidelity ceiling**: typically 85–95% of the original brand (noted in each style header), using open-source font substitutes and no WebGL effects.
- **Bundled sub-skills stay verbatim**: `answer-me-with-html/`, `visual-explainer/`, and `extract-taste/` are copied verbatim (the latter two MIT — see their `LICENSE` files). Do not modify them directly.

## Repository structure

```text
OhMyHtml/
├── SKILL.md                  # the skill (design → generate → style → review)
├── README.md / README.en.md  # repo index (中文 / English)
├── egm/
│   ├── README.md             # EGM: default-on design + goldfish review
│   └── page_brief_template.md
├── references/
│   ├── layout-spacing.md     # layout & spacing baseline from 6 official design systems
│   ├── logo.md               # logo / brand-mark principles
│   ├── interaction.md        # interaction behaviour spec (keyboard/focus/ARIA)
│   ├── color.md              # colour derivation principles (Lab/OKLCH interpolation, scales, contrast)
│   ├── typography.md         # typography principles (wrapping, tracking, tabular nums, metric matching)
│   ├── wording.md            # UI microcopy principles (verb+object, error wording, undo first)
│   ├── deslop.md             # deslop checklist (words/interface/layout/behaviour)
│   └── chinese-prose.md      # Chinese prose AI-tone reference (CC BY-NC)
├── review/
│   └── README.md             # quadruple-review guide + redesign audit for existing UIs (Norman/Krug questions, before/after format)
├── styles/
│   ├── *.md                  # 17 independent self-contained styles (and growing)
│   ├── assets/
│   │   ├── specimens/        # one standard specimen per style + overview sheet
│   │   ├── 10-styles/        # reference images 01–10
│   │   └── one-bit-pixel/    # reference screenshots, light + dark
│   └── recipes/
│       └── obsidian-plus-glass.md  # optional: Obsidian page + glass floaters
├── answer-me-with-html/      # primary generator: explainer pages (do not modify)
├── visual-explainer/         # figure layer; whole-page when the figure IS the page (MIT, do not modify)
└── extract-taste/            # style intake: reference → measure → new style (MIT, do not modify)
```

## Star & follow

If OhMyHtml saves you from another purple-gradient AI page, consider giving it a **Star** to track upcoming styles, and feel free to suggest UI references in the Issues.
