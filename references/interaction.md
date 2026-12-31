# Interaction behaviour — principles reference

Interaction principles adapted from
[Vercel Labs UI SDK](https://ui-sdk.dev) (Apache-2.0); paraphrased
here, no packages, files, or code bundled. This is not a style and
does not change the style count. OhMyHtml pages are single files with
no framework or build chain, so everything below must be implementable
in vanilla JS/CSS in one file. Appearance belongs to the style layer
(`styles/` tokens win); this reference governs how interactive parts
behave. Hit-target sizes come from `references/layout-spacing.md`;
modality discipline aligns with the HIG notes in `styles/apple.md`.

## Core idea: compose from behaviour pieces

A component is an assembly of behaviour pieces — focus, keyboard
navigation, selection, popup positioning, dismissal, drag,
virtualisation, and the ARIA those need — with appearance layered on
top. Do not hand-roll a "Select" as one blob; decide which pieces it
needs (popup + selection + typeahead) and implement each piece to the
rules below. The same pieces recombine into a combobox, a rating, a
stepper, or a component nobody has named yet. If a behaviour is not
needed, do not fake it; if it is needed, it is not optional polish.

## Roving focus (composite widgets)

Tabs, toolbars, menus, listboxes, radio groups, and ratings are one
widget to the keyboard, not N stops:

- Exactly **one Tab stop** per composite; Tab enters at the active
  item, Tab again leaves the widget.
- **Arrow keys** move within it (Left/Right for horizontal, Up/Down
  for vertical, both where the layout is a grid); **Home/End** jump
  to first/last.
- State whether movement **wraps** or **clamps** at the ends; pick
  wrap for menus/toolbars, clamp for ratings/steppers, and be
  consistent on the page.
- Long lists get **typeahead**: typing letters jumps to the next item
  starting with them; the buffer resets after a short pause.
- Disabled items are skipped by arrows, never focusable, and still
  readable (`aria-disabled` where the pattern needs it visible).

## Focus management

- The focus ring is never removed without an equally visible
  replacement; `:focus-visible` styling comes from the style's accent
  token, at least 2px and offset from the element.
- **Focus order equals visual order.** No positive `tabindex`, no
  DOM order that contradicts the layout.
- A modal **traps** focus while open and **returns focus to its
  trigger** on close. A non-modal popup returns focus on Esc.
- **Focus recovery:** when the focused element is removed (item
  deleted, row collapsed), focus moves to the nearest logical
  neighbour — never silently to `<body>`.
- Long pages get a **skip link** to the main content as the first
  focusable element.

## Popup, popover, menu, tooltip

- Anchored layers stay inside the viewport: flip above/below or
  shift sideways when space runs out; never clip off-screen.
- **Esc closes the topmost layer only.** Click/tap outside dismisses
  non-modal layers; scrolling the page does not strand a detached
  popup (close it or keep it anchored).
- Triggers carry `aria-haspopup`, `aria-expanded`, and
  `aria-controls` pointing at the layer; state updates on every
  open/close, not just the first.
- Menus: arrows move, typeahead jumps, Enter/Space activates and
  closes, Esc closes without activating, Left/Right opens/closes
  submenus where they exist.
- Tooltips appear on **focus as well as hover**, after a short delay,
  and never hold the only copy of essential information. Nothing
  important is hover-only.

## Selection model

- Declare the model up front: **single** vs **multi** select; multi
  supports Shift for range and Ctrl/Cmd for toggle, like a file
  manager, and says so in visible hint text where it is not obvious.
- State lives in ARIA, not just colour: `aria-selected` on options,
  `aria-checked` on radio/checkbox patterns, and selection is never
  conveyed by colour alone.
- **Selection follows focus** (arrows both move and select — radio
  groups, automatic tabs) vs **explicit activation** (arrows move,
  Enter/Space selects — menus, manual tabs): pick one per widget,
  state it, and do not mix them on one page. Prefer explicit
  activation when selecting triggers expensive or destructive work.

## Dialog and sheet

- `role="dialog"`, `aria-modal="true"`, labelled by its heading
  (`aria-labelledby`); a description, when present, via
  `aria-describedby`.
- Initial focus goes to the first meaningful control — not reflexively
  the close button. For destructive confirmations, initial focus sits
  on the **safe** action.
- No nested modals; one primary action per dialog. (Modality
  discipline: see `styles/apple.md` HIG notes — confirm only
  destructive actions, sheets are self-contained with Done/Cancel.)
- Closing by Esc, backdrop, or button all take the same path and all
  restore focus to the trigger.

## Forms

- Every input has a programmatically associated `<label>`; placeholder
  text is not a label.
- Errors are tied to their field with `aria-describedby`, the field
  gets `aria-invalid="true"`, and on submit failure focus moves to an
  **error summary** listing the problems with links to the fields.
- Use `inputmode` and `autocomplete` so mobile keyboards and autofill
  do the right thing; do not block paste.
- **Stepper / rating** keyboard pattern: arrows change the value by
  one step, Home/End go to min/max, PageUp/PageDown jump by a larger
  step where the range is wide. Expose the value with slider semantics
  (`role="slider"`, `aria-valuemin/max/now`) or as a radio group —
  never as a row of clickable divs with no value announced.

## Drag, reorder, resize

- Every drag interaction has a **keyboard alternative**: pick up /
  move / drop with keys, or explicit up/down controls. Pointer-only
  reordering is a defect, not a simplification.
- Announce grab, move position, and drop through a live region;
  `aria-grabbed`/`aria-dropeffect` where the pattern uses them.
- Pointer and touch both work; **Esc cancels** mid-drag and restores
  the original position. Resize handles are focusable and
  arrow-adjustable.

## Live regions and async feedback

- Toasts and status updates use `aria-live="polite"`; `assertive` is
  reserved for errors that block the task, used sparingly.
- Async results (saved, loaded, failed, count changed) are announced;
  focus does **not** move for non-critical updates.
- Loading states are announced once, not on every spinner tick;
  skeleton/placeholder content is hidden from assistive tech
  (`aria-hidden`) until real content lands.

## Motion

Motion principles paraphrased from Emil Kowalski's skills
(emilkowalski/skills); principles only, no files bundled.

- **Frequency gate first:** actions seen 100+ times a day get no
  animation, and anything invoked from the keyboard gets none either
  — repeated motion reads as lag. Reserve animation for occasional,
  spatial, or state-clarifying moments.
- **Easing by direction:** entering/exiting elements ease out (fast
  start, gentle settle); elements moving within the screen ease
  in-out. Never ease-in for UI — a slow start feels unresponsive.
  Prefer a custom curve over stock keywords, e.g.
  `cubic-bezier(0.23, 1, 0.32, 1)` for entrances.
- **Duration bands:** press feedback 100–160ms; ordinary UI
  transitions under 300ms; exits run faster than entrances (leaving
  needs less ceremony than arriving).
- **Press and enter scale:** a pressed control scales to about 0.97;
  entering elements start around scale 0.9–0.95 with opacity, never
  from scale 0 (nothing in the real world grows from a point).
- **Origin tells the story:** a popover/menu grows from its trigger
  (`transform-origin` at the trigger edge); a modal is the exception
  and stays centred, since it belongs to the screen, not a control.
- **Tooltip chains:** the first tooltip waits its delay; once one is
  open, moving to a neighbouring trigger shows the next instantly —
  the user has already paid the waiting cost.
- **Springs for gestures:** drags and other interruptible,
  velocity-carrying gestures use spring physics so a flick keeps its
  momentum and can be grabbed mid-flight; keep bounce subtle
  (about 0.1–0.3) or none. Timed tweens suit discrete state changes.
- **Cheap properties only:** animate `transform` and `opacity`;
  layout properties (width/height/top/left) jank and reflow.
- **Reduced motion means gentler, not none:** honour
  `prefers-reduced-motion` by dropping travel/parallax/autoplay and
  shortening or fading instead — state changes must still read
  clearly, just without the journey.
- **Hover gating:** hover effects apply only where hover is real
  (`@media (hover: hover) and (pointer: fine)`); touch must not get
  stuck hover states, and nothing essential is hover-only (below).

## Touch

- Hit targets ≥44px with ≥8px between adjacent targets (baseline:
  `references/layout-spacing.md`); visual size may be smaller, the
  hit area may not.
- Hover may enhance, never gate: every hover-revealed action is also
  reachable by focus and by touch.

## Pattern table

| Component | Behaviour pieces | Keys | ARIA |
| --- | --- | --- | --- |
| Tabs | roving focus, selection | ←/→, Home/End, Enter (manual) | `tablist/tab/tabpanel`, `aria-selected`, `aria-controls` |
| Menu / dropdown | popup, roving focus, typeahead, dismissal | ↑/↓, typeahead, Enter, Esc | `menu/menuitem`, `aria-haspopup/expanded` |
| Listbox / combobox | popup, selection, typeahead | ↑/↓, typeahead, Enter, Esc, Shift/Ctrl (multi) | `listbox/option`, `aria-selected`, `aria-activedescendant` or roving |
| Radio group / rating | roving focus, selection-follows-focus | ←/→/↑/↓, Home/End | `radiogroup/radio`, `aria-checked` (or slider for rating) |
| Stepper / slider | value stepping | ←/→/↑/↓, Home/End, PgUp/PgDn | `slider`, `aria-valuemin/max/now` |
| Dialog / sheet | focus trap, dismissal, focus return | Esc, Tab cycle | `dialog`, `aria-modal`, `aria-labelledby` |
| Tooltip | popup (non-modal), delay | focus shows, Esc dismisses | `tooltip`, `aria-describedby` |
| Toast / status | live region | — (no focus steal) | `status`/`alert`, `aria-live` |
| Reorderable list | drag + keyboard alternative, announcements | Space grab, arrows move, Space drop, Esc cancel | live region, `aria-grabbed` |
| Toolbar | roving focus | ←/→, Home/End | `toolbar`, labelled groups |

## Testing checklist (before delivery)

- **Keyboard-only walkthrough loop:** mouse down, full Tab walk from
  the top (Tab/arrows/Enter/Space/Esc alone, no trap outside a
  modal), fix every dead end or invisible focus, then re-walk from
  the top — a fix is not verified until the second walk passes.
- **Focus visible at every step**, in visual order, and restored
  sensibly after dialogs, popups, and deletions.
- **Esc behaviour:** closes the topmost layer only; cancels drags;
  never loses work silently.
- **Names, roles, states:** every control has an accessible name;
  expanded/selected/checked/invalid states match what is on screen.
- **Zoom 200%** and narrow viewport: popups still on-screen, targets
  still ≥44px, nothing essential hover-only.
- Reduced-motion and touch passes: function intact with motion
  gentled (no travel/parallax) and with no hover at all; frequent
  and keyboard-invoked actions carry no animation to begin with.


## Native platform first, Baseline-checked

(Principles adapted from GoogleChrome/modern-web-guidance; paraphrased.)

- **Prefer native platform features over JS reimplementation:**
  `<dialog>` for modals, `popover` for non-modal popups, `:has()`
  for parent-state styling, scroll-driven animations for scroll
  effects — each with its support check below, never assumed.
- **Before using a newer CSS/browser feature, check Baseline /
  browser support** for the page's audience; if not Baseline
  widely available, ship a fallback that keeps function (not
  just looks) or gate with `@supports` / feature detection.
  A feature that silently does nothing in one browser is a bug,
  not a progressive enhancement, when content depends on it.
- **Component-level responsiveness uses container queries**, not
  viewport breakpoints: a card/sidebar/panel responds to the
  space it actually gets, so it survives being placed in a
  narrow column on a wide screen. Viewport media queries stay
  for page-level layout (columns, margins, navigation mode).

## Control specifics: forms and feedback

(Principles adapted from Cuvii's skills, cuvii.dev/skills; paraphrased.)

- **Loading keeps the button's width:** swap label for spinner
  inside the same box; a button that shrinks/grows on submit
  shifts everything around it.
- **Reserve space for error messages** (min-height slot under
  the field) so validation appearing doesn't push the form —
  layout jump while reading an error is its own error.
- **Validate on blur or submit, not while typing.** Mid-typing
  errors punish people for not having finished. Exception:
  live format hints that never block.
- **Paste-then-normalize:** accept pasted codes/numbers as-is,
  strip spaces and separators on input; never reject a correct
  value for its formatting.
- **Codes and IDs are text, not numbers:** store and render as
  strings so leading zeros survive (「00123」 is not 123).
- **Submit points at the missing field** — scroll/focus to it
  and say what's needed — instead of a silently disabled
  submit button the user can't interrogate.
- **Preserve input on failure:** a failed submit keeps every
  field's value; retyping is the punishment users remember.
- **The whole row is clickable for a checkbox** (label wraps
  the row), not just the 16px box; the ≥44px target rule
  applies to the row.
