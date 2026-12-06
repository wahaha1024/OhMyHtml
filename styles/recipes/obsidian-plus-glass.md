# Recipe (optional): ObsidianUI page + Liquid Glass floats

> **This is one example combination, not a default style.** ObsidianUI and Liquid Glass each work on their own — see [obsidian-ui.md](../obsidian-ui.md) and [liquid-glass.md](../liquid-glass.md). Use this recipe only when you want an Obsidian page with glass on its floating surfaces.

## The combination, in one sentence

**A monochrome Obsidian page, with liquid glass reserved for anything that floats above it.** The page itself is solid Obsidian (near-black on white in light, pure black `#000000` in dark, flat surfaces defined by 1px hairline borders, tight bold Inter Tight headlines, restrained shadows, short 0.22–0.32s motion). Glass appears only where a surface lifts off the page — dialogs, popovers, toasts, floating nav — as a frosted pane (white 0.6 tint + 10.25px blur + 1.5 saturation in light; near-black 0.6 tint in dark), with large radii (24–38px), a soft diffuse shadow, and a scale-in from 92%.

## The one rule: solid is the page, glass is the float

| Surface | Material | Why |
|---|---|---|
| Page background, sections, headers, footers | Solid Obsidian | The page is the ground; it must be opaque and calm |
| Cards, tables, forms, code blocks, reading text | Solid Obsidian | Content needs full contrast and zero blur cost |
| Buttons, badges, inputs, tabs (in flow) | Solid Obsidian | Controls in the page flow stay solid and crisp |
| Dialog / modal | **Glass** (38px) | It rises over the page while the page dims and waits |
| Popover / dropdown / menu | **Glass** (16px) | It unfolds from its button, floating over content |
| Toast | **Glass** (pill) | It arrives over the page, then leaves |
| Floating nav / dock | **Glass** (pill) | It floats over scrolling content |
| Floating panel / search overlay | **Glass** (24px) | It hovers above the page |
| Lightbox / image viewer | **Glass** frame | The frame floats; the image stays sharp |

Rules that follow:

1. **Never glass the whole page.** A full-page glass background is unreadable and defeats the Obsidian base. Glass is for floating surfaces only.
2. **Glass needs something behind it.** Frosted glass is only visible when there is content, a gradient, or an image behind it to blur. On a flat pure-black / pure-white void it degrades to a bordered panel. If a glass surface will sit over a flat area, put a subtle gradient or image band behind it.
3. **One primary action per view, and it is solid.** Even inside a glass dialog, the main action is the solid Obsidian primary button (near-black fill in light, white fill in dark). Glass buttons are for secondary actions on glass.
4. **Text on glass uses the same foreground tokens.** Never invent a new text color for glass; contrast comes from the tint + blur, and the tint is tuned so `--foreground` stays readable.
5. **Glass is not a substitute for a border.** Every glass surface still gets its 1px `--glass-border` plus the top inner highlight — the rim is what makes it read as glass.
6. **Don't stack glass on glass.** One frosted layer per view; inner surfaces inside a dialog stay solid.

## Tokens: Obsidian base + glass additions

Use the Obsidian tokens verbatim from [obsidian-ui.md](../obsidian-ui.md) §2 (light + dark). Then **add** these glass tokens alongside them (from [liquid-glass.md](../liquid-glass.md) §2 — same values, listed here so the combination is copy-paste ready):

Light (`:root`) additions:

```css
--glass-bg:rgba(255,255,255,0.6); --glass-bg-strong:rgba(255,255,255,0.75);
--glass-border:rgba(0,0,0,0.15);
--glass-highlight:inset 0 1px 0 rgba(255,255,255,0.65);
--glass-dim:rgba(0,0,0,0.3);
--glass-btn-bg:rgba(255,255,255,0.25);
```

Dark (`.dark`) additions:

```css
--glass-bg:rgba(10,10,10,0.6); --glass-bg-strong:rgba(10,10,10,0.75);
--glass-border:rgba(255,255,255,0.2);
--glass-highlight:inset 0 1px 0 rgba(255,255,255,0.12);
--glass-dim:rgba(0,0,0,0.3);
--glass-btn-bg:rgba(255,255,255,0.12);
```

Shared (both themes):

```css
--glass-blur-sm:8px; --glass-blur:10.25px; --glass-blur-lg:16px; --glass-blur-xl:24px;
--glass-saturate:1.5;
--glass-radius-sm:16px; --glass-radius:24px; --glass-radius-lg:38px; --glass-radius-pill:9999px;
--glass-shadow-sm:0 4px 16px rgba(0,0,0,0.12);
--glass-shadow:0 8px 32px rgba(0,0,0,0.16);
--glass-shadow-dark:0 12px 40px rgba(0,0,0,0.6);
--ease:cubic-bezier(0.22,1,0.36,1); --dur-fast:0.22s; --dur-glass:0.28s; --dur-slow:0.32s;
```

## Radii, motion (combined)

- **Solid radii (Obsidian):** 6/8/10/14px. **Glass radii:** 16px popover · 24px card/panel · 38px dialog · pill toasts/nav. Glass radii are deliberately larger than solid ones — the roundness is part of what separates the two materials. Concentric rule for nested solid surfaces: `outerRadius = innerRadius + padding`.
- **Motion:** one ease `cubic-bezier(0.22,1,0.36,1)`; hover/focus 0.22s; glass entrance 0.28s. Glass entrance: `opacity 0 + scale 0.92 (+ translateY 8px for dialogs) → opacity 1 + scale 1`. Exit: `opacity 0 + scale 0.96`, 0.18s. Honor `prefers-reduced-motion`.
- **Backdrop-filter gotchas:** always include `-webkit-backdrop-filter` (Safari). Never put `filter` / `transform` / `overflow: hidden` on an ancestor of a `position: fixed` glass element; fixed glass (dialog, toast, floating nav) must be a direct child of `<body>`. Don't animate `backdrop-filter` itself; animate `opacity` / `transform` only.

## Components

- **Solid components** (page flow): use Obsidian's — card, button, badge, input, tabs — from [obsidian-ui.md](../obsidian-ui.md) §6. Copy them as-is.
- **Glass components** (floating surfaces only): use liquid-glass's — `.glass-card`, `.glass-dialog`, `.glass-popover`, `.glass-toast`, `.glass-dock`, `.btn-glass`, `.badge-glass`, `.input-glass`, `.tabs-glass` — from [liquid-glass.md](../liquid-glass.md) §5. Copy the ones you need as-is.
- **Dark / light for glass:** light white 0.6 tint, dark near-black `rgba(10,10,10,0.6)` tint (stays in the Obsidian pure-black family). Text on glass is always `--foreground` / `--muted-foreground`; low contrast → raise the tint to `--glass-bg-strong` (0.75), never change the text color.

## How to build a page in this combination

1. Start from the Obsidian standalone starter ([obsidian-ui.md](../obsidian-ui.md) §9) — the whole page solid.
2. Add the glass token additions above to the `:root` / `.dark` blocks.
3. Copy in the glass components you need from [liquid-glass.md](../liquid-glass.md) §5 (dialog + toast + dock are the usual three).
4. Give every glass surface a backdrop with content or a gradient — never glass on a flat void.
5. Test both themes — dark glass must stay near-black, light glass white.

## Checklist

1. Page built solid first (Obsidian): hero gradient text, cards, solid buttons, one primary action per view.
2. Glass only where something floats: dialog, popover, toast, floating nav, floating panel.
3. Glass radii 16/24/38/pill; solid radii 6/8/10/14; never stack glass on glass.
4. Glass entrance: scale 0.92 → 1, 0.28s; exit 0.18s.
5. Focus ring 3px at 50% ring color; hit targets ≥36px; honor `prefers-reduced-motion`.
6. `-webkit-backdrop-filter` everywhere `backdrop-filter` appears; fixed glass as a direct child of `<body>`.
