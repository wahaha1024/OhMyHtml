# Colour derivation — principles reference

Principles adapted from [gka/chroma.js](https://github.com/gka/chroma.js)
(BSD) and its author's articles
[How to avoid equidistant HSV colors](https://www.vis4.net/blog/avoid-equidistant-hsv-colors/)
and
[Mastering multi-hued color scales](https://www.vis4.net/blog/mastering-multi-hued-color-scales/);
paraphrased here, no code or files bundled. This is not a style and does
not change the style count. A named style's tokens win; this reference
governs how new colours are *derived* when a style is silent or a scale,
gradient, or adapted theme must be built.

## Interpolate in a perceptual space

- Build gradients and scales by interpolating in **Lab / Lch / OKLCH**,
  never raw RGB: RGB midpoints go muddy and grey (blue→yellow passes
  through sludge, not green).
- Never take equidistant steps in **HSV/HSL** either: its "value/lightness"
  is physical, not perceived — fully saturated yellow and blue share a
  value but not a brightness, steps bunch unevenly within one hue, and
  yellow-green dominates any hue rotation. Equal numbers ≠ equal perceived
  steps.
- Lab/Lch/OKLCH distance approximates perceived difference, so equal steps
  look equal and midpoints stay vivid. OKLCH is the CSS-native spelling of
  the same idea; Lab/Lch is what chroma.js speaks.

## Multi-hued scales

- **Lightness monotonic, always.** A sequential scale reads by lightness
  first; hue variation only aids discrimination. If lightness wiggles,
  the order reads wrong no matter how pretty the hues.
- **Hue path deliberate:** pick endpoints (and at most a couple of control
  hues) so the path passes through hues that help — e.g. pale yellow →
  orange → deep red — not whatever a straight line happens to cross.
- **Smooth with bezier, then correct lightness.** Straight multi-stop
  interpolation kinks at each stop and desaturates the middle; treat
  intermediate colours as bezier control points (curve need not pass
  through them), then re-linearise lightness along the scale so steps are
  perceptually even. Check the lightness curve, not just the swatches.

## Deriving adapted tokens (opposite theme, muted variants)

Ties to the `styles/` workflow: when a style needs a dark counterpart, a
muted/disabled variant, or a tint/shade ramp it doesn't specify —

1. Convert the seed colour to Lab/Lch (or OKLCH); **step lightness in
   even increments, keep hue**, and scale chroma down as lightness nears
   the extremes (full chroma at very light/dark lightness clips or glares).
2. Don't just invert lightness for the opposite theme: re-step from the
   new background, keep the hue identity, and re-check every pairing.
3. **Contrast-check** text pairings at ≥ 4.5:1 (large text ≥ 3:1) on the
   actual background token, not on white/black by assumption.
4. **Delta-E check** neighbours that must read as distinct (adjacent
   scale steps, chart series, status colours): if two tokens are within
   a just-noticeable difference, they are one colour wearing two names —
   merge or separate them deliberately.

## Data-viz scales

- **Sequential** (one direction, low→high): single- or multi-hue,
  monotonic lightness. **Diverging** (meaningful midpoint, e.g. zero):
  two hues meeting at a pale neutral centre, symmetric lightness arms.
  **Qualitative** (categories, no order): distinct hues at *matched*
  lightness/chroma so no category shouts louder — and few enough to tell
  apart (past ~8, label directly instead).
- **Class breaks match the distribution:** equal-interval only for even
  data; skewed data wants quantile breaks (equal counts) or a log scale
  (orders of magnitude). State the break method on the figure; a pretty
  scale over wrong breaks is a wrong chart.
- Don't hand-roll what **ColorBrewer** already solved: its sequential /
  diverging / qualitative schemes are perceptual, print- and
  colourblind-checked starting points — adapt hue to the style, keep the
  lightness structure.

## In generated pages: CSS native, no library

- Generated single-file pages use CSS equivalents, never a bundled
  chroma.js: `color-mix(in oklch, …)` for tints/shades/hover states,
  `oklch()` tokens for derived ramps, and gradient interpolation hints
  (`linear-gradient(in oklch, …)`) so browser gradients don't go muddy.
- chroma.js itself is a **local derivation tool only**: run it via
  `npx`/node at authoring time to compute a scale or check delta-E /
  contrast, then paste the resulting values (hex/oklch) into the page or
  style file. Nothing of it ships in the page.
- **Runtime gap:** CSS `color-mix` cannot compute quantile/log class
  breaks or data-driven scale steps at runtime. For interactive
  charts, precompute the discrete scale array at generation time and
  hardcode it in the page, or inline a minimal mapping function
  (value → break index → colour) — never pull in a colour library
  for this.
