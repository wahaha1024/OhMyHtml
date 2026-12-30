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

## Motion and touch

- Honour `prefers-reduced-motion`: remove or shorten transitions,
  no parallax/autoplay movement; state changes still read clearly
  without animation.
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

- **Keyboard-only walkthrough:** every action reachable and operable
  with Tab/arrows/Enter/Space/Esc alone; no keyboard trap outside a
  modal.
- **Focus visible at every step**, in visual order, and restored
  sensibly after dialogs, popups, and deletions.
- **Esc behaviour:** closes the topmost layer only; cancels drags;
  never loses work silently.
- **Names, roles, states:** every control has an accessible name;
  expanded/selected/checked/invalid states match what is on screen.
- **Zoom 200%** and narrow viewport: popups still on-screen, targets
  still ≥44px, nothing essential hover-only.
- Reduced-motion and touch passes: function intact with animation
  off and with no hover at all.
