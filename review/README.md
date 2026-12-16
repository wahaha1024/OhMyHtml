# Review — Pixelwise QA (default-on)

Every HTML page built with OhMyHtml is audited with Pixelwise **before** it is delivered. Review is on by default; it is not opt-in and does not need to be asked for.

## Tool

Pixelwise CLI, run via `npx pixelwise`. Free, version 0.2.0.

- Requires Node 22+ and a Chromium. If the browser ever needs re-downloading, the default CDN can time out through some proxies — use the China mirror: `PIXELWISE_DOWNLOAD_MIRROR=1`.
- The full agent workflow (scan → judge → report → fix → verify) lives in the Pixelwise skill. This guide is the short version for OhMyHtml's generate flow, where review-and-fix is part of delivery rather than a separate report-then-wait step.

## Audit

Run on the finished page (a file or a URL):

```bash
npx pixelwise <file|url> --no-ai --lang zh
```

Flags:

| Flag | Meaning |
|---|---|
| `--no-ai` | Fully local, deterministic rules only. No hosted AI review. Use this by default. |
| `--lang zh` | Chinese report. Use this by default. |
| `--design-system <path>` | Check the page against declared design tokens (the style it uses). Pass the token file for the style(s) applied to the page; Pixelwise flags values that drift from those tokens. |
| `--out <dir>` | Where to write the report (default `./pixelwise-report/<host>-<time>.html`, one self-contained HTML file). |
| `--serve` | Serve the report on 127.0.0.1 after writing it. |
| `--ci` | Plain-line output for pipelines. |

For a deeper pass (multiple pages, mobile, dark mode), use the scan form:

```bash
npx pixelwise scan <file|dir|url> --no-ai --format json --out <review dir>/desktop.json
npx pixelwise scan <file|dir|url> --no-ai --viewport 375x812 --format json --out <review dir>/mobile.json
npx pixelwise scan <file|dir|url> --no-ai --color-scheme dark --format json --out <review dir>/dark.json
```

Read the JSON findings only through `npx pixelwise findings <review dir>/desktop.json <review dir>/mobile.json <review dir>/dark.json` — never read the raw JSON.

## What it checks

Contrast (including text over images and gradients), tap/click target size and spacing, alignment to shared guides, spacing and radius consistency, type scale and line height, accessibility (names, roles, landmarks, headings, focus indicators, via axe-core), responsiveness, dark mode and hover states, motion duration, design-system token deviation, and 320px reflow. Every finding shows the measured value beside the expected one, with a picture and a copyable fix.

## Anti-slop yellow lights (taste-level, Goldfish + author)

Pixelwise measures deterministic facts — contrast, target size,
alignment, token drift. Those are the **red lights**: measurable,
must-fix. It cannot judge **template decoration**: the visual
tells that make a page read as generic AI output even when every
measurement passes. Those are **yellow lights** — taste-level,
checked by the Goldfish reviewer and by the author in the polish
loop (SKILL.md section 4), never by Pixelwise. A yellow light is
not automatically a defect: a named style may prescribe it (Stripe's
mesh, Arc's gradient frame). It is a defect when it appears by
default, carrying no information.

Flag any of these that the brief and the style file did not ask for:

- **Eyebrow label**: an all-caps micro-label floating above every
  heading (`FEATURES`, `HOW IT WORKS`) that repeats the heading.
- **Fake numbering**: `01 / 02 / 03` on sections or cards that are
  not a sequence the reader must follow in order.
- **One-word colour swap**: a single word in the headline coloured
  or gradient-filled for emphasis, with no semantic reason.
- **Button tail arrow**: `→` appended to every button and link,
  including ones that go nowhere new.
- **A · B · C middot chains**: middot-separated keyword strings
  standing in for a sentence (`Fast · Simple · Powerful`).
- **Accent bar on a rounded card**: the left coloured stripe on a
  soft card, the single most copied AI card treatment.
- **Purple/violet gradient** as hero background, button fill, or
  gradient text — unless the named style owns it.
- **Emoji as icons**: emoji standing in for an icon set, status
  markers, or section bullets.
- **2026 default look, self-check**: warm cream ground + high-
  contrast serif display + terracotta/clay accent + all-caps micro
  labels + numbered sections. Any two together: stop and ask where
  they came from — the brief, the style file, or the model's habit.
  The previous generation's tells (purple gradient, Inter-only,
  three feature cards) count the same way.

Division of labour: Pixelwise = red lights (facts, must-fix);
Goldfish + polish loop = yellow lights (taste, fix or explicitly
contest as a deliberate style choice). Never invent a token or
redesign the page to clear a yellow light; removing the decoration
is usually the fix.

## Fix order

1. **Must-fix first:** failing text contrast, controls with no accessible name, focusable controls with no visible focus, content clipped or unreachable at 320px or 200% zoom, meaning by colour alone.
2. **Then:** layout drift (alignment, spacing, radius off the style's scale), type-scale issues, missing states.
3. **Then:** polish notes.

Fix values against the page's own style tokens (the style in `styles/` it uses). Never invent a new token, and never redesign the page to satisfy the audit. A finding that is a deliberate design choice is left alone and noted as such.

## Re-check

After fixing, run the same audit again and confirm:

- the must-fix findings are gone,
- no new findings appeared.

Only then deliver the page. When delivering, say in one or two lines what the review found and fixed. Do not paste the full report into chat unless the user asks.

## If the CLI cannot run

If Pixelwise cannot run (no Node 22+, no browser, offline), say so once, continue with a careful by-hand check of contrast, spacing, alignment, and the 320px reflow, and mark the scan-dependent coverage as not reviewed. Do not claim a review happened when it did not.
