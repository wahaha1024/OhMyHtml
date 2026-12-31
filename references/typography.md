# Typography reference

Principles adapted from Cuvii's skills (cuvii.dev/skills);
paraphrased, no files bundled. Named style tokens govern face,
scale, and colour; this file governs how type is set when the
style leaves it open.

## Wrapping and grouping

- **Don't break phrases on wrap.** Keep names, numbers+units,
  and short fixed phrases together: `&nbsp;` inside the phrase,
  `text-wrap: balance` on headings, `text-wrap: pretty` on body
  copy. A heading that wraps leaving one orphan word is a defect,
  not bad luck.
- **Spacing groups before lines do.** ~4px within a group
  (label to value, icon to text), ~24px between groups; if the
  gap ratio is clear, divider lines are usually unnecessary —
  add a line only when spacing alone can't separate.
- **Avoid widow last lines:** a paragraph ending in a single
  short word (or one Chinese character) gets rebalanced
  (`text-wrap: pretty`, slight measure change, or nbsp on the
  last phrase) rather than shipped.
- **Truncate paths keeping the filename:** `…/project/src/app.ts`,
  never `…/project/src/ap…`. The filename is the identity; the
  directory is context. Same for URLs and IDs with a meaningful
  tail.

## Numbers and code

- **Amounts and aligned figures use `font-variant-numeric:
  tabular-nums`** so digits don't jitter between rows, states,
  or live updates. Proportional figures stay in prose.
- **Inline code sits ~2px smaller than body text** (mono faces
  render optically larger); keep line-height from the body so
  rows don't breathe unevenly. 中文混排：行内代码与汉字之间
  留一个窄空格或靠 padding，不要贴死。

## Scale, spacing, hierarchy

- **Letter-spacing follows size:** small caps and labels track
  out (+0.04–0.08em), large headings tighten (−0.01–−0.02em)
  with line-height ~1.1–1.2; body text tracks at 0. 中文标题
  不加字距（汉字方块字，加距即散），拉丁小标签才 track out。
- **Hierarchy comes from the scale, not decoration:** one clear
  size/weight step between levels; if two levels need colour
  *and* size *and* weight to tell apart, the scale is wrong.
- **Language menus use the system font** for each language's own
  name (中文 / English / 日本語…), so every option renders in a
  face that actually has its glyphs.

## Fallback metrics (no layout shift)

- When a webfont loads late or fails, fallback metrics decide
  whether the page jumps. Match the fallback with
  `size-adjust`, `ascent-override`, `descent-override`, and
  `line-gap-override` in the `@font-face` for the local
  fallback, tuned so line breaks and block heights barely move
  on swap. 中文 webfont 体积大、加载慢，这条尤其重要；
  优先系统字体栈，确需 webfont 时子集化 + metric matching。
