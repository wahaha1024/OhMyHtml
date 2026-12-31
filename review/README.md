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

## Layout & spacing checklist (against the baseline)

Pixelwise already measures spacing/radius consistency and alignment to shared guides. The checks below are the semantic half it cannot judge — whether the spacing *means* the right thing — checked by the author in the polish loop and the Goldfish, against `references/layout-spacing.md` (style tokens win over the baseline):

- **On-ladder:** every margin/padding/gap is a ladder value (4/8/12/16/24/32/48/64/80, exceptions 2/20/40) or a style token — no arbitrary px (13px, 27px…) without a stated optical reason.
- **Proximity reads correctly:** related elements sit closer than unrelated ones; group-internal spacing is at least one ladder step below group-to-group spacing; a heading is closer to the content it introduces than to the block above it.
- **Same weight, same spacing:** repeated items (cards, list rows, buttons) use identical gaps and padding; any deviation is a deliberate hierarchy signal, not drift.
- **Grid discipline:** blocks start/end on column boundaries of one grid system (12-col by default); gutters are one fixed value per breakpoint (16 under 840px, 24 above), columns fluid.
- **Margins & measure:** page side margin 16px under 600px / 24px above (generator pages keep their margin override); body lines stay within ~40–60 characters — wide screens gain a pane/column instead of longer lines.
- **Breakpoint behaviour:** <600 single column, 840+ may go two-pane; narrowing steps spacing down the ladder (24→16) rather than inventing values; content caps and centres at 1600+ instead of stretching.
- **Hit targets:** interactive hit areas ≥44×44px with ≥8px between adjacent targets, even when the visible glyph is smaller (padding expands the target, not the artwork).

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

HIG floor checks (principles adapted from [Apple Human Interface
Guidelines](https://developer.apple.com/design/human-interface-guidelines/),
paraphrased; checked by author/Goldfish, Pixelwise verifies the numbers):

- **44px targets**: every interactive hit area ≥44×44px, adjacent
  targets ≥8px apart; a smaller visual is fine only when padding
  expands the hit area.
- **Colour not sole meaning**: every colour-coded state also carries
  a label, icon shape, position or weight change.
- **Modality discipline**: in-place feedback first, confirm only
  destructive actions, sheet = one self-contained task with
  Done/Cancel, alert only for critical decisions, never nested modal.

Division of labour: Pixelwise = red lights (facts, must-fix);
Goldfish + polish loop = yellow lights (taste, fix or explicitly
contest as a deliberate style choice). Never invent a token or
redesign the page to clear a yellow light; removing the decoration
is usually the fix. The polish loop also runs the deslop pass
(`SKILL.md` section 4.1) — a section-by-section cleanup of copy,
borders, KPI tiles, layout, and behaviour, fixed by removal;
the user's words, the named style's tokens, and project design
rules outrank it.

## Impeccable check (fourth check, external local skill)

Impeccable is not bundled in OhMyHtml; the installed copy lives at
`~/workspace/custom-skills/impeccable/` and is called in place
(`SKILL.md` section 4.2). Division of labour: Pixelwise measures
values, Impeccable's detector catches slop patterns deterministically,
Goldfish + polish loop judge taste.

- Gate: `npx impeccable detect <file|url>` when available (63 rules;
  Muse has no design hook, CLI only). Unavailable CLI: say so,
  never fake a run.
- Ordering: `critique` scored ranking orders competing fixes;
  `audit` covers accessibility / performance / responsive gaps
  Pixelwise does not.
- Steer vocabulary (bolder, quieter, distill, polish, harden,
  clarify…) is the revision language when the user asks in those terms.
- Precedence: user's words → named `styles/` tokens + project design
  rules → Impeccable suggestions. Its `DESIGN.md`/`PRODUCT.md` never
  override `styles/`; visual-explainer figure rules govern figures.
  Telemetry/update-check can be disabled (e.g.
  `IMPECCABLE_NO_STALENESS_CHECK=1`); never enable telemetry for the user.

## Redesign audit (existing UI/page, on request)

The checks above guard pages OhMyHtml generates. When the user instead
hands over an **existing** UI or page and asks to audit, redesign, or
unslop it, run this mode. It reuses the existing baselines rather than
restating them: spacing against `references/layout-spacing.md`,
decoration against the deslop pass (SKILL.md 4.1) and the yellow
lights above, interactive behaviour against
`references/interaction.md`, Chinese copy against
`references/chinese-prose.md`. What this mode adds is the usability
audit below and a fixed deliverable format. (Adapted from a public
UI-audit prompt pattern plus Don Norman's and Steve Krug's usability
principles; the eight-principle lens, finding format, and improvement
sequence adapted from dickwu/apple-design-skill, MIT; Apple HIG
principles paraphrased — official source:
https://developer.apple.com/design/human-interface-guidelines/ .
Principles only, no guideline text copied.)

### 1. Inventory before opinions

List what is actually there before proposing anything: components and
their variants, colours in use, interactive states present/missing
(hover, focus, active, disabled, loading, empty, error), hierarchy
levels, and every arbitrary value (off-ladder spacing, one-off radius,
ad-hoc font size/weight, near-duplicate greys). The arbitrary-values
list is the audit's evidence base — most inconsistency findings cite it.

### 2. Usability audit (Norman + Krug, as questions)

Walk the screen as a first-time user and answer, per element:

- **Affordance / signifiers:** does everything clickable look clickable
  and everything non-clickable look inert? Does an input look like an
  input before it is focused? Any control discoverable only by hover?
- **Feedback:** does every action produce an immediate, visible
  response? Is system status (loading, saved, selected, progress)
  visible without asking? Can the user tell what just happened and
  what state things are in now?
- **Constraints:** are invalid actions prevented (disabled/hidden with
  a reason) instead of erroring after the fact? Do destructive actions
  have a forcing function (confirm, type-to-confirm, undo window)
  proportional to their cost?
- **Mapping:** do controls sit where their effect happens, in the same
  order/direction as the thing they affect? Would the layout still make
  sense with the labels covered?
- **Conceptual model:** does the screen behave the way its appearance
  promises, consistently with the rest of the product and with platform
  conventions? Any element that means two things, or two elements that
  mean one?
- **Don't make me think (Krug):** is every choice self-evident at a
  glance, with no pause-to-decode moment? Users scan, they do not read:
  is the page scannable (clear visual hierarchy = importance, headings
  that say something, clickables obvious)? Are needless words omitted?
  Do conventions win over novelty unless novelty is the point? Is it
  always clear what page/section this is and where the user is?

A "no" is a finding; name the element and the question it failed.

**Eight-principle lens (Apple HIG, paraphrased).** One pass over the
whole page, one question each; a weak answer is a finding even when
every element above passes:

- **Purpose:** can you say in one sentence what this page is for, and
  does the first screen prove it?
- **Agency:** can the user act, undo, and leave freely — or does the
  page funnel, trap, or decide for them?
- **Responsibility:** does the page protect the user (privacy, cost,
  destructive consequences stated before commitment)?
- **Familiarity:** do controls and words match what users already know
  from the platform and the web, unless novelty is the point?
- **Flexibility:** does it adapt — viewport, text scaling, input mode,
  light/dark — without losing function?
- **Simplicity:** is everything on screen earning its place, with the
  primary action obvious?
- **Craft:** do alignment, spacing, type, and states hold up at pixel
  level, including empty/error/loading states?
- **Delight:** is there one moment of care (a signature detail, a
  well-judged transition) rather than decoration everywhere?

### 3. Findings grouped by four goals

1. **Consistency** — alignment, borders, gaps, states, hierarchy
   against the inventory; arbitrary values snapped to the ladder/tokens.
2. **System strength** — concrete token upgrades: missing variants,
   elevation, radius, shadow, interaction states; a refined type scale
   (sizes, weights, line-heights); one cohesive icon style.
3. **Usability** — the section-2 failures, ordered by how many users
   they stop.
4. **Editing / deletion** — redundant labels, weak hierarchy,
   decorative noise. Delete aggressively: fewer, stronger elements.
   Every deletion is listed explicitly, with what it was costing.

### 4. Deliverable format

Every finding is written **What / Why / Fix**:

- **What:** the element (named, locatable) and the problem observed.
- **Why:** the rule it breaks, cited by name and source — a section of
  this repo (`references/interaction.md`, layout-spacing baseline, a
  named style's tokens) or an official HIG page by name. No citation,
  no finding; taste alone goes to the yellow lights, not the audit.
- **Fix:** the concrete change, in the page's own stack and tokens —
  values, not adjectives.

Then the summary artefacts:

- **Before/after rationale** for each major change: what it was, what
  it became, which goal/finding it answers. Minor snaps to the ladder
  can be batched into one line.
- **Updated specs:** the spacing, typography, icon, and token deltas as
  values someone can apply, not adjectives.
- **Deletion list** and **kept list**: what was removed, and what was
  intentionally kept despite looking like a candidate (and why).
- The redesign itself, reviewed by the normal four checks before
  delivery. The bar: it should feel inevitable rather than designed —
  if a change needs a paragraph to justify, it probably is not one.

Precedence as elsewhere: the user's words → named style tokens /
project design rules → this audit. A deliberate brand choice flagged
by the audit is reported, not silently normalised.

**Improvement path (optional, when asked to improve, not just
audit).** Align to the style library first: pick (or confirm) the
named style in `styles/` and align the page to its tokens — do not
re-plan a fresh token system that bypasses the library. Only where
no existing style fits, plan the token system on paper: palette,
type roles, layout wireframe, one signature element, motion.
Critique the plan against generic defaults first — if it would fit any
product unchanged, sharpen it until it could only be this one. Then
sequence the fixes by defect order: accessibility first, structure
second, polish last; never polish a page whose structure is still
moving.

## Evidence habit + finish gate

Principles paraphrased from Dionisselami/thinkui; principles only —
its paid MCP is **not adopted** (no account, key, or dependency).

- **Pattern evidence before invention:** when a design decision
  needs pattern evidence (how do real products handle this flow,
  empty state, pricing table…), look at real product screens/flows
  first — web search, screenshots, the product itself — before
  inventing from memory. Take the reasoning (why that hierarchy,
  that order, that default), not the pixels; check the licence
  before reusing any asset, copy, or imagery found that way.
- **Finish gate, before delivery (scoped):** for **interactive
  modules**, all four states exist and were looked at — empty,
  loading, error, success — not just the happy path; static
  explainer/chart pages are exempt from the state check (never add
  fake skeletons or invented loading states to satisfy it).
  Content is real (actual names, numbers, copy), never lorem
  or placeholder filler standing in for a decision. The page has
  **one winning element** — the single thing a cold reader
  remembers — with everything else supporting it rather than
  competing; multi-metric dashboards are exempt (several metrics
  legitimately share top billing — judge hierarchy within each).
  A page that fails the gate within its scope is not finished,
  however clean its measurements.

## Fix order

1. **Must-fix first:** failing text contrast (on glass/translucent surfaces, test at the brightest background area behind the text, not the average), controls with no accessible name, focusable controls with no visible focus, content clipped or unreachable at 320px or 200% zoom, meaning by colour alone.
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
