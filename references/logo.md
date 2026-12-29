# Logo / brand mark — principles reference

Principles adapted from
[op7418/logo-generator-skill](https://github.com/op7418/logo-generator-skill)
(MIT); paraphrased here, no files, code, or templates bundled. This is
not a style and does not change the style count. When the user names
an OhMyHtml style, that style's tokens win for colour and type; this
reference governs the mark itself and how variants are presented.

## Workflow

1. **Gather:** product name, industry/category, the one core concept
   (connection, flow, security, origin…), and preferences
   (minimal/layered, cold/warm, geometric/organic). Ask only what
   cannot be inferred; a name plus a concept is enough to start.
2. **Generate variants:** at least **6 distinct SVG marks**, spanning
   pattern families (below) and complexity — single-element marks
   through layered ones. Six variations of one idea is not six
   variants. Each variant gets a one-line rationale: what the form
   says about the concept.
3. **Compare on one page:** an interactive HTML grid, every variant
   at the same size on the same ground, name + rationale under each,
   plus a small-size row (favicon scale) and a reversed row (dark
   ground) so weak marks expose themselves before selection.
4. **Iterate:** the user picks favourites; adjust parameters (size,
   spacing, rotation, weight) or combine elements across variants.
   Re-run the checklist after every change.
5. **Export:** the chosen mark as SVG (the editable source of truth)
   plus PNG renders at the sizes the product needs (favicon 16/32,
   app icon 180/512, social 1024). Wordmark lockups keep clear space
   of at least the mark's smallest element on every side.
6. **Showcase:** present the final mark on a few presentation
   backgrounds (below) in the comparison page or a delivery page.
   Showcase here is CSS/SVG only — no image-generation API is wired
   in; if the user wants rendered showcase imagery, that needs an
   image model they provide.

## Eight non-negotiables

1. **1–2 core elements, 5–6 shapes total.** If a shape cannot be
   named as part of the concept, it comes out.
2. **Negative space is half the design:** at least 40–50% of the
   canvas stays empty. A mark that fills its box reads as clip art.
3. **Precise proportions, on a `viewBox="0 0 100 100"` grid:**
   primary stroke 2.5–4, secondary stroke 2, dot radius 2–8,
   element spacing at least 8–12. Values come from this scale, not
   from eyeballing each shape.
4. **Asymmetry creates tension.** Perfect symmetry is static and
   forgettable; offset, interrupt, or vary one thing on purpose.
5. **Restraint by default:** one colour (`currentColor`), no
   gradient, no shadow, no outline-plus-fill doubling. Every
   element justifies its existence; decoration is a defect.
6. **One focal point.** The eye lands in one place first; competing
   centres mean the concept is not yet decided.
7. **Structural stability (visual mass):** the mark must hold
   together at a glance — dense line systems (6–8 lines), solid
   shapes, or thick strokes. Two or three thin lines feel fragile
   and vanish at small sizes.
8. **Cutouts are rounded.** Negative-space subtractions get rounded
   corners, never sharp notches, so the mark stays friendly at
   every size and matches rounded UI geometry.

## Pattern families — form carries meaning

Pick the family from the concept, not from taste; say the mapping in
the variant's rationale.

| Family | Forms | Says |
|---|---|---|
| Dot matrix | concentric dot rings | origin, emanation, signal from a centre |
| Dot matrix | rounded-rect grid, cells selectively removed to form a letter | modularity, systems, building blocks |
| Dot matrix | capsules/dots travelling a path | flow, journey, progress |
| Dot matrix | hexagon honeycomb | distributed network, collective structure |
| Geometric | concentric rings | focus, layers, depth |
| Geometric | arc segments with gaps | iteration, cycle, refresh |
| Geometric | boolean intersection of two shapes | synthesis, collaboration, overlap of domains |
| Geometric | nested polygons | containment, levels, security |
| Line system | dense repeated lines, one interrupted or bent | rhythm with a signature break; mass from repetition |
| Node network | 2 main nodes + satellites, gooey merged joins | connection, hub-and-spoke, community |
| Radial burst | rays of alternating length from one centre | energy, broadcast, dawn — rhythm with variation |
| Punched shape | solid circle/disc with a negative-space star or letter subtracted | the symbol is the absence; subtract rather than add |
| Single path | one closed loop (infinity, knot, orbit) | one perfect element beats five mediocre ones; continuity |

## SVG practice

- `viewBox="0 0 100 100"`, `fill`/`stroke="currentColor"` so the
  mark inherits the page's ink and the named style's tokens.
- Geometric primitives (`circle`, `rect`, `line`, simple `path`
  arcs) over complex freehand paths; if a path needs many commands,
  the mark is probably too complicated.
- Semantic `<g>` groups per element, `<defs>` + `<use>` for repeated
  dots/rays, `clipPath` for punched/negative-space masking instead
  of hand-traced outlines.
- No embedded raster, no external fonts inside the mark; a wordmark
  is page text beside the SVG, not paths pretending to be type.
- Test the mark at 16×16 (favicon) and 512×512 before presenting:
  if the concept dies at 16, simplify until it survives.

## Checklist before presenting

- [ ] Element count: 1–2 core, ≤6 shapes
- [ ] Negative space ≥40% of canvas
- [ ] Stroke/dot/spacing values from the scale above
- [ ] One focal point; deliberate asymmetry present
- [ ] Visual mass holds (not 2–3 fragile thin lines)
- [ ] Cutouts rounded; no gradient/shadow/multi-colour by default
- [ ] Legible at 16×16 favicon and clean at 512
- [ ] Works in one colour, reversed on dark, and in the named
      style's accent if one is named
- [ ] Breathing room: clear space around the mark in every lockup

## Showcase backgrounds (CSS-only presentation)

Twelve presentation grounds, six dark and six light. In OhMyHtml
these are CSS backgrounds behind the SVG mark in the comparison or
delivery page — gradients, noise via SVG `feTurbulence` or repeating
radial dots, blur for frosted surfaces. Pick 3–4 that fit the
product; showing all twelve is a catalogue, not a presentation.

Dark:
- **Void** — absolute black, silver micro-noise; hardcore tech.
- **Frosted horizon** — titanium grey, soft organic texture;
  premium hardware feel.
- **Fluid abyss** — deep purple fluid gradient; AI-native.
- **Studio spotlight** — carbon grey with an editorial light pool;
  magazine quality.
- **Analog liquid** — metallic sheen over a solid base; creative
  brands.
- **LED matrix** — dark ground, glowing dot grid; retro-digital.

Light:
- **Editorial paper** — off-white with paper grain; humanistic.
- **Iridescent frost** — silver-grey with holographic hints; tech
  hardware.
- **Morning aura** — warm ivory, pastel wash; approachable AI.
- **Clinical studio** — pure white, geometric shadows;
  algorithm-driven.
- **UI container** — frosted-glass rounded container on a soft
  ground; SaaS platforms.
- **Swiss flat** — one solid colour, zero effects; timeless
  authority. Pairs naturally with the Swiss & Braun style.

Showcase grounds are presentation, not identity: the mark must also
stand alone on plain white and plain black, or it is not finished.
