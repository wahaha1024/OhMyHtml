# OhMyHtml

My personal HTML toolkit: **design + styles + page generator + review**, as one usable skill.

- **Design (EGM)** — every page is designed first with the Elephant-Goldfish Model: the Elephant drafts a short page brief, a Goldfish (fresh subagent, no conversation history) reviews the finished page cold, and you approve. Design is on by default, not opt-in. See [egm/README.md](egm/README.md).
- **Styles** — a small library of independent, self-contained HTML styles. Use one on its own, reuse it across projects, or mix two.
- **Page generator** — the bundled `answer-me-with-html` skill turns an answer into a one-page visual HTML explainer.
- **Review** — every HTML page gets a Goldfish review plus a Pixelwise audit before it is delivered. Review is on by default, not opt-in.

## Styles

| Style | File | One line |
|---|---|---|
| ObsidianUI | [styles/obsidian-ui.md](styles/obsidian-ui.md) | Monochrome and precise: no brand hue, pure-black dark mode, hairline 1px borders, Inter + Inter Tight. |
| Liquid Glass | [styles/liquid-glass.md](styles/liquid-glass.md) | Frosted-glass material for floating surfaces: dialogs, popovers, toasts, floating nav — blur + tint, large radii, spring motion. |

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
2. **Generate** the page with the bundled `answer-me-with-html` skill (you write the content draft; its `am` CLI does layout, colours, dark mode, and diagrams).
3. **Style** it with one of the styles above — or a mix, per the recipes guidance.
4. **Review** it twice before delivering — first a Goldfish review by a fresh subagent that only sees the brief, the HTML, and the style file(s), then a Pixelwise audit; fix the findings, re-check. Review is default-on. For complex work (new style, multi-page / interactive, ambiguous requirements), use the full EGM loop in [egm/README.md](egm/README.md): brainstorm → draft a design doc → 5-stage Goldfish review → resolve → implement.

The skill file is [SKILL.md](SKILL.md). The page generator lives in [answer-me-with-html/](answer-me-with-html/) (copied verbatim, do not modify). The review guide is [review/README.md](review/README.md).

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

Convention — one self-contained file per style:

1. Create `<style-name>.md` in `styles/`.
2. It must be usable on its own: its own tokens (light + dark), its own components (concrete CSS), and its own standalone starter template (a complete demo page). No dependency on any other style file.
3. Keep the file's header in the same shape as the existing ones: a one-line "standalone style" note, a source link, then the look in a few sentences, tokens, typography, components, dark/light handling, Do/Don't, starter, and a checklist.
4. Add one row to the Styles table above (name, file, one-line description), and to the table in `SKILL.md`.
5. If the new style mixes well with an existing one, you may add a recipe under `styles/recipes/` — clearly labeled as optional, never as the default. Recipes reference the style files; they don't duplicate their tokens.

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
