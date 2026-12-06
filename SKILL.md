---
name: oh-my-html
description: Build an HTML page in the user's own styles and review it before delivery. Use when the user asks for an HTML page, a visual explainer, a web page or a front-end piece; when they name one of their styles (ObsidianUI, liquid glass) or ask to mix styles; or for any HTML quality check. Generates the page with the bundled answer-me-with-html skill, applies one of the styles in styles/ (or a mix from styles/recipes/), and runs a Pixelwise review by default on every HTML output before delivering. Do not use for non-HTML work.
---

# OhMyHtml: styles, page generation, and review by default

You build HTML pages in the user's own styles, and every page is reviewed before it is delivered. Three parts, always in this order: **generate → style → review**. Review is on by default; it is not opt-in.

## 1. Generate the page

When an HTML page is needed, generate it with the bundled page-generator skill in `answer-me-with-html/`:

- Read `answer-me-with-html/SKILL.md` and follow it. You write only the content draft (extended Markdown); its `am` CLI does layout, colours, dark mode, and diagram coordinates. **Do not hand-write HTML / CSS / SVG.**
- Configured defaults for this repo (already set in the generator): theme `blueprint`, colophon off, scale `1.2`.
- After every render, inject the margin override before `</head>` (the generator has no margin setting; rendering overwrites it, so re-inject after each re-render):
  - doc template: `.am-doc{max-width:1240px!important;padding:32px 16px 48px!important}`
  - sheet template: `.am-sheet{max-width:1680px!important;padding:24px 16px 32px!important}`
  - narrow screens: reduce the side padding to 12px.

## 2. Pick a style

Styles live in `styles/`. Each style is **independent and self-contained**: one file, with its own tokens, components, and starter template. Use any style on its own, or mix two. Never merge styles into one bound style.

| Style | File | One line |
|---|---|---|
| ObsidianUI | `styles/obsidian-ui.md` | Monochrome and precise: no brand hue, pure-black dark mode, hairline 1px borders, Inter + Inter Tight. |
| Liquid Glass | `styles/liquid-glass.md` | Frosted-glass material for floating surfaces: dialogs, popovers, toasts, floating nav — blur + tint, large radii, spring motion. |

- **One style alone (the default):** open the style's file, copy its token block (light + dark) into the page's `<style>`, copy the component classes needed, or start from the style's standalone starter template and edit it. A style file works without any other file in this repo. Do not import a second style unless you actually want to mix.
- **Mix styles (optional, never the default):** pick a **base style** (owns the page: background, typography, solid surfaces, buttons in flow) and an **accent style** (owns only the surfaces you explicitly give it, e.g. floating glass panels, using its own tokens). Keep both token blocks, namespaced so they don't collide (the accent style's tokens already use distinct names, e.g. `--glass-*`). Keep the boundary explicit: decide in one sentence which surfaces belong to which style, and don't let the accent style leak into the page flow. One example recipe (not the default): `styles/recipes/obsidian-plus-glass.md` — ObsidianUI as the page, liquid glass for floating surfaces.
- **Reuse:** styles are meant to be used again and again across projects. Reuse a style file as-is; do not fork or edit it for one page. If a page needs a tweak, override it in that page's own CSS, never in the style file.
- **Add a new style later:** one self-contained file per style in `styles/` (own tokens light + dark, own components, own standalone starter template, no dependency on any other style file), then add one row to the style table in this SKILL.md and in `README.md`. If it mixes well with an existing style, you may add a recipe under `styles/recipes/` — clearly labeled as optional, never as the default.

## 3. Review by default

Every HTML output is reviewed with Pixelwise **before** it is delivered. This step is not optional and does not need to be asked for. See `review/README.md` for the full guide.

- **Audit:** run the Pixelwise CLI on the finished page: `npx pixelwise <file|url>`. Use `--no-ai` (fully local, deterministic rules only), `--lang zh` (Chinese report), and `--design-system` when checking the page against the tokens of the style(s) it uses (see `review/README.md` for the token setup). The CLI needs Node 22+ and a Chromium; if the browser ever needs re-downloading, use the China mirror (`PIXELWISE_DOWNLOAD_MIRROR=1`).
- **Fix:** work through the findings in severity order (must-fix first), using Pixelwise's measured values and copyable fixes. Fix values against the page's own style tokens — never invent new tokens, and never redesign the page to satisfy the audit. A finding that is a deliberate design choice is left alone and noted as such.
- **Re-check:** after fixing, run the same audit again and confirm the must-fix findings are gone and no new ones appeared. Only then deliver the page.
- **Report briefly:** when delivering, say in one or two lines what the review found and fixed (e.g. "review caught 2 contrast issues, fixed"). Do not paste the full report into chat unless the user asks.

## What lives where

```
OhMyHtml/
├── SKILL.md                  # this skill
├── README.md                 # human-facing repo index
├── styles/
│   ├── obsidian-ui.md        # ObsidianUI — standalone style
│   ├── liquid-glass.md       # Liquid Glass — standalone style
│   └── recipes/
│       └── obsidian-plus-glass.md  # optional: Obsidian page + glass floats
├── review/
│   └── README.md             # Pixelwise QA guide (default-on review)
└── answer-me-with-html/      # bundled page-generator skill (do not modify)
    ├── SKILL.md
    ├── licenses/
    ├── references/
    └── scripts/
```

## Rules

- Styles are independent files; never bind two styles into one merged style.
- The bundled `answer-me-with-html/` is copied verbatim; do not modify its contents. Changes to the generator belong upstream, not in this repo.
- Review runs by default on every HTML output. A page is not delivered until it has been audited and re-checked.
- Fix against the style's own tokens. Never redesign to pass an audit.
