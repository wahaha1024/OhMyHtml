# EGM for OhMyHtml — Design with an elephant, review with a goldfish

This is OhMyHtml's adaptation of the Elephant-Goldfish Model (EGM).
It is **not** a copy of the upstream plugin, and no upstream skill files
are vendored here. The method is re-written here for one-page HTML work.

Upstream: [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)
(Apache 2.0, "Design with an elephant. Review with a goldfish.")
EGM is a workflow, not a model and not an LLM. It is spec-driven
development: write the design first, then have it reviewed by agents
that did not sit through the conversation that produced it.

## Upstream EGM install (Claude Code / Codex) — kept, optional

OhMyHtml's EGM adaptation in this folder is built in — no separate
install is needed to use it here. But if you want the full upstream
EGM plugin (brainstorm / draft / review / resolve / bootstrap /
drift-report / lite) in Claude Code or Codex as well, keep these
upstream install commands:

### Claude Code

```bash
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm
```

Then use `/egm:egm-brainstorm`, `/egm:egm-draft`, `/egm:egm-review`, etc.

### Codex CLI

```bash
codex plugin marketplace add google/elephant-goldfish-model
codex plugin add egm@egm
```

Then select the EGM skill from the skill picker. Start a new session
after installing, in either harness.

## The three roles

| Role | Context it holds | What it does here |
|---|---|---|
| **Elephant** | The project, the requirements, earlier decisions, the whole conversation | Explores the page idea and drafts the page brief / design doc |
| **Goldfish** | Only the brief (or design doc), the generated HTML, and the style file(s) it references — nothing else | Reads it cold, like a first-time reader, and finds missing assumptions, unclear structure, unverifiable claims, and implementation risks |
| **You** | Goals and constraints | Resolves trade-offs, approves the design, decides what to build |

The isolating step is what makes the review mean something. A review
done in the same context, by the same agent that drafted the page, is
**not** a Goldfish review. If no fresh subagent can be spawned, stop
and say so — do not relabel a self-review as a Goldfish review.

## Default pipeline (EGM-Lite, for a single HTML page)

This is the default for every HTML page built with OhMyHtml.
It runs before the Pixelwise audit; Pixelwise is a separate,
tool-based check and does not replace the Goldfish review.

```
brief (Elephant) → generate → Goldfish review → resolve → Pixelwise → deliver
```

### 1. Elephant: write a short page brief first

Before generating, write a brief to a file (do not dump it in chat).
Keep it short — one page of notes, not a 40-page spec:

- **Audience and goal:** who reads this page, what they should understand or do after reading it.
- **Key points and claims:** the facts / numbers / conclusions the page must state, and where each one comes from. Anything unverified is marked `[UNVERIFIED]`.
- **Structure:** sections in order, what each section must cover.
- **Style:** which style in `styles/` (or which mix from `styles/recipes/`), and why.
- **Non-goals:** what the page deliberately does not cover.
- **Alternatives weighed:** any layout / structure / style option rejected, with one line on why.

Template: `egm/page_brief_template.md`. Save the brief next to the
page work (e.g. `design_brief.md` in the working directory).

### 2. Generate

Generate the page with `answer-me-with-html/` as in `SKILL.md`
(section 1), apply the chosen style (section 2), and inject the
margin override after every render.

### 3. Goldfish: fresh-context review

Spawn **one fresh subagent** (in Muse: `subagent.spawn`) and give it
**only** these three things — no conversation history, no authorial
justification, no chat summary:

1. the page brief file,
2. the generated HTML file,
3. the style file(s) the page uses.

Prompt it, verbatim in spirit, as a Goldfish reviewer:

> You are a Goldfish reviewer. You have seen none of the conversation
> that produced this page. Read only the brief, the HTML, and the
> style file(s). Be adversarial, not polite: lead with what is wrong,
> missing, or risky. Suppress stylistic nitpicks. Report findings only,
> each tagged `[P0]` blocker, `[P1]` defect, `[P2]` polish, or `[P3]` nit,
> with file and line / section references. Reply `[✅ LGTM]` only if
> there are strictly zero findings.

Review it against these lenses (HTML adaptation of EGM's lenses):

| Lens | What it catches |
|---|---|
| **First-time reader / comprehension** | A stranger cannot follow the page from the brief + HTML alone; structure, headings, or transitions assume knowledge that was never written down |
| **Content accuracy** | A claim, number, date, or conclusion in the HTML is not in the brief, contradicts the brief, or is marked `[UNVERIFIED]` with no source |
| **Structure / scope** | Sections missing, out of order, or beyond the brief's scope; YAGNI — decoration or sections deletable without losing the goal |
| **Style-token fidelity** | Colours, spacing, radius, or type that drift from the style file's own tokens; a new token invented instead of using the style's |
| **Anti-slop yellow lights** | Template decoration the brief/style never asked for — eyebrow labels, fake 01/02/03 numbering, one-word colour swaps, button tail arrows, A · B · C middot chains, accent-bar cards, purple gradients, emoji icons, the 2026 cream+serif+terracotta default look (full list: `review/README.md`). Taste-level: flag as P2, or P1 when the page's whole look is the default |
| **Accessibility & mobile** | Contrast, missing names / focus, clipped content at 320px — the things Pixelwise will also measure, caught here first as a reader |

The Goldfish writes its findings to a file (e.g.
`goldfish_review_report.md` next to the brief). It does not edit the page.

### 4. Elephant: resolve

The Elephant (main agent) triages the findings in the working context:

- **PROPOSE FIX:** verified defect or missing piece, with a concrete fix.
- **CONTEST:** false alarm, misunderstanding, or deliberate design choice — with one line of evidence why the page is correct as-is. Record contested findings so a later round does not re-open them.

Apply the approved fixes, then re-run the Goldfish review **once**
on the changed page if any P0/P1 was fixed. Two consecutive clean
rounds (no P0/P1, reviewer actually ran) is converged; a reviewer
that failed or returned no report is recorded as **not run**, never
as zero findings. Cap: 2 rounds for a single page — after that, list
the open findings and ask the user.

### 5. Pixelwise, then deliver

Only after the Goldfish round is settled, run the Pixelwise audit in
`review/README.md` (audit → fix → re-check). Deliver the page with a
one-or-two-line note on what each review found and fixed.

## Full EGM (for complex work, not the default for a single page)

Use the full loop when the work needs design decisions before any
page is built: a new style, a multi-page / interactive piece, a new
repo structure, or requirements that are still ambiguous.

```
brainstorm → draft design doc → 5-stage Goldfish review → resolve → implement
```

- **Brainstorm:** clarify the idea in chat, then run a Goldfish swarm
  across the lenses above and save the agreed direction to
  `concepts_brief.md`. Do not spawn reviewers until the user confirms
  the anchored hypothesis.
- **Draft:** turn the brief into a design doc under `docs/designs/`,
  one section at a time (Overview & Goals, Technical Plan,
  Alternatives Considered, Detailed Implementation), pausing for the
  user's approval after each section. No code / no HTML in the design
  doc — structure, files, and decisions only.
- **Review (5 stages, each in a fresh context):** Initial Zoom Out,
  Comprehension, Design Critique, Intermediate Zoom Out, Implementation
  Readiness. Each stage writes its own report file; the user decides
  after each stage whether to continue, fix first, or pause.
- **Resolve:** work through the findings with the user, agree what
  changes, apply only the approved edits, then implement.

Do not force the full loop on a small, clear fix. Upstream EGM says
so explicitly, and the same applies here.

## When to skip, and when not to

- **Default (EGM-Lite):** every new HTML page.
- **Full EGM:** new style, multi-page / interactive, ambiguous requirements.
- **Skip Goldfish, say so in one line:** a trivial fix (typo, one token
  value, re-render after a Pixelwise fix) where there is nothing new
  for a cold reader to misunderstand. The Pixelwise re-check still runs.
- **Never skip silently:** if the Goldfish step was skipped or could
  not run, say so when delivering — do not claim a review happened
  when it did not.

## Rules

- Goldfish reviewers run in a fresh context, with only the brief +
  HTML + style file(s). No conversation history.
- Findings are written to files, not dumped in chat. Chat carries a
  short summary and the file path.
- Critique first, no glazing: lead with what is wrong, missing, or
  risky. Do not call an idea "great" / "brilliant" / "perfect".
- Fix against the brief and the style's own tokens. Never redesign
  the page to satisfy a review.
- A review does not replace tests or human judgment — and here it
  does not replace the Pixelwise audit either.
