# Deslop checklist

Principles adapted from [gwevans/skills deslop-ui](https://github.com/gwevans/skills),
MIT; paraphrased, no files bundled. Applied from SKILL.md section 4.1:
walk the finished page section by section, fix each violation by
removing or simplifying — never by adding decoration to compensate.
When the list is clean, look once more for anything that can still go.
The same pass applies when restyling or cleaning up an existing screen.
A checklist item a named style deliberately prescribes is a style
choice, not a violation — note it and move on. Precedence: the global
stack in SKILL.md Rules.

- **Words earn their place.** Cut copy the reader does not need in
  order to act; move secondary explanation into a tooltip instead
  of a sublabel under every field or heading. One name per concept
  across the whole page, each fact stated once, one label per
  input (a second line only for an error). Write plainly and
  literally: no slogans, no cute headings, no "X, not Y" framing,
  buttons labelled with the action they perform rather than a
  generic submit. No eyebrow labels, padded 01/02 numbering, or
  all-caps microcopy; no keyword strings stitched together with
  separators; no ornamental characters in headings or lists; and
  never invent metrics or social proof — show real numbers or the
  real interface.
- **Less interface, not more.** Remove counts, KPI tiles, share
  bars, and timestamps nobody can act on. Borders are a last
  resort: use as few as possible, never nest a box inside a box,
  and never a coloured stripe down a card's left edge as an accent.
  Badges are for exceptions that genuinely need attention. Colour
  carries meaning or it goes; build hierarchy from size and weight
  first. No glows, pulsing dots, sparkle or emoji icons. Hide a
  section that does not apply to this reader; an empty state gets
  a call to action only when the reader can actually supply the
  missing content.
- **Layout groups by meaning.** Related items sit close, groups
  are separated by clearly larger gaps, and a control sits next to
  the thing it changes. On a 14-inch screen the main content is
  visible without scrolling, and each view has one dominant
  element. Use the project's shared container at its full width
  instead of stacking extra max-widths; padding belongs to the
  parent, one alignment per section, sibling controls the same
  size and precisely aligned. Reserve space for loading, hover,
  and selected states so nothing shifts, and never change font
  weight to show selection.
- **Behaviour stays predictable.** A clickable row is clickable
  across its whole width, with a cue visible before hover. Lead
  with the summary and cap long lists behind an expander. One
  loading skeleton, shaped like the layout it stands in for. One
  solid primary button per view; dialogs never open inside
  dialogs; tab and filter state lives in the URL so it can be
  shared and restored.
- **Consistency over novelty.** Reuse the components already on
  the page, and when one changes, update its siblings on other
  screens too. Simple does not mean plain — keep one strong visual
  anchor. A logo stands in for the brand name rather than spelling
  it out; monospace is reserved for machine text (code, IDs,
  values). Charts use straight segments and square markers, and
  isolated data points are shown, not smoothed away.
- **Leave no debris.** Critique the screen yourself, remove one
  more thing, and only then show it. When UI comes out, its dead
  markup, styles, and plumbing come out with it.
