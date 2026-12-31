# Liquid Glass — Design System Reference

> **元数据** — 温度：中性 · 适配媒介：浮层材质：弹窗、浮动导航、toast（非整页） · 纯 HTML 还原度：≈90%（无 WebGL 折射，frosted 近似） · 中文排印：玻璃上中文正文需提高 tint 不透明度保对比；长中文不放玻璃

> Standalone style in the [OhMyHtml](../README.md) repository. Self-contained — use it on its own, or mix it with another style (see [recipes/obsidian-plus-glass.md](recipes/obsidian-plus-glass.md) for one optional combination).

Source: [`bilalgursen/liquid-glass`](https://github.com/bilalgursen/liquid-glass) (React 19 liquid-glass component library, MIT, 1231★, studied 2026-12-06). The library is a real WebGL2 refraction engine (zero-dependency `engine.ts`) plus DOM-snapshot backgrounds, with damped-spring motion. **This style does not port the WebGL engine.** For plain HTML/CSS, the glass is a frosted pane — `backdrop-filter: blur + saturate` over a tinted translucent fill — which reaches ~90% of the visual effect at zero dependency cost. The glass parameters below are the ones proven in my own work (Oh My X popup / GlassDialog). Material techniques (specular rim, edge refraction, adaptive tint) paraphrased from the wider liquid-glass ecosystem — 0kzh/glisse, AndrewPrifer/liquid-dom, Kyant0/AndroidLiquidGlass, sdegenaar/liquid_glass_widgets; no code copied.

## 1. The liquid-glass look, in a few sentences

Glass is a **material**, not a page system. A liquid-glass surface is a frosted pane floating over something — a gradient, an image, a busy page — that it blurs, saturates, and bends at the rim. The pane itself is translucent (white 0.6 tint in light, near-black 0.6 tint in dark), with a soft diffuse shadow, a 1px rim, a faint top inner highlight, and large round corners (16–38px, pill for toasts and floating nav). Motion is a springy scale-in from 92%. There is no brand hue; the only color is the backdrop showing through the frost.

Use it for: dialogs, popovers, toasts, floating nav/docks, floating panels, lightboxes — any surface that rises over the page. It is the material for **floating UI**.
Do **not** use it as-is for: the whole page background, long reading text, data tables, code blocks, or primary buttons. Glass needs a backdrop to be visible; on a flat void it degrades to a bordered translucent panel.

## 2. Tokens

### The base (minimal neutral page, so glass has something to sit on)

Liquid glass is a material layer, not a full page system — it needs a page underneath. The base below is a plain, generic neutral palette, deliberately minimal. It is **not** another design system: swap it for any page style you like (including ObsidianUI — see the optional recipe). The glass tokens in the next table are the actual style.

Light (`:root`):

| Token | Value | Role |
|---|---|---|
| `--bg` | `#ffffff` | Page background |
| `--fg` | `#111111` | Body text |
| `--surface` | `#ffffff` | Solid surface |
| `--surface-2` | `#f4f4f5` | Muted surface |
| `--muted-fg` | `#71717a` | Secondary text |
| `--border` | `#e4e4e7` | Hairline borders |
| `--primary` / `--primary-fg` | `#18181b` / `#fafafa` | Solid primary button fill / text on it |
| `--ring` | `#a1a1aa` | Focus ring |

Dark (`.dark`):

| Token | Value | Role |
|---|---|---|
| `--bg` | `#0a0a0a` | Page background (near-black) |
| `--fg` | `#fafafa` | Body text |
| `--surface` | `#0a0a0a` | Solid surface |
| `--surface-2` | `#18181b` | Muted surface |
| `--muted-fg` | `#a1a1aa` | Secondary text |
| `--border` | `#27272a` | Hairline borders |
| `--primary` / `--primary-fg` | `#fafafa` / `#18181b` | Solid primary button fill (white on black) |
| `--ring` | `#71717a` | Focus ring |

### Glass tokens (the style itself)

Light (`:root`):

| Token | Value | Role |
|---|---|---|
| `--glass-bg` | `rgba(255,255,255,0.6)` | Glass fill, light (tint 0.6) |
| `--glass-bg-strong` | `rgba(255,255,255,0.75)` | Glass fill when more opacity is needed |
| `--glass-border` | `rgba(0,0,0,0.15)` | Glass rim, light |
| `--glass-highlight` | `inset 0 1px 0 rgba(255,255,255,0.65), inset 1px 0 0 rgba(255,255,255,0.35), inset 0 -1px 0 rgba(0,0,0,0.08)` | Specular rim: top+left light, bottom shade, light |
| `--glass-dim` | `rgba(0,0,0,0.3)` | Page dim behind a dialog, light |
| `--glass-btn-bg` | `rgba(255,255,255,0.25)` | Glass button fill, light |

Dark (`.dark`):

| Token | Value | Role |
|---|---|---|
| `--glass-bg` | `rgba(10,10,10,0.6)` | Glass fill, dark (near-black tint 0.6) |
| `--glass-bg-strong` | `rgba(10,10,10,0.75)` | Glass fill when more opacity is needed |
| `--glass-border` | `rgba(255,255,255,0.2)` | Glass rim, dark |
| `--glass-highlight` | `inset 0 1px 0 rgba(255,255,255,0.12), inset 1px 0 0 rgba(255,255,255,0.06), inset 0 -1px 0 rgba(0,0,0,0.35)` | Specular rim: top+left light, bottom shade, dark |
| `--glass-dim` | `rgba(0,0,0,0.3)` | Page dim behind a dialog, dark (use `0.45` if the backdrop is busy) |
| `--glass-btn-bg` | `rgba(255,255,255,0.12)` | Glass button fill, dark |

Shared glass + motion tokens (both themes):

| Token | Value | Role |
|---|---|---|
| `--glass-blur-sm` | `8px` | Small glass (toasts, chips) |
| `--glass-blur` | `10.25px` | Default glass blur (proven value) |
| `--glass-blur-lg` | `16px` | Large dialog over a busy backdrop |
| `--glass-blur-xl` | `24px` | Full-screen overlay panels |
| `--glass-saturate` | `1.5` | Saturation boost under the blur (proven value) |
| `--glass-radius-sm` | `16px` | Popover / menu |
| `--glass-radius` | `24px` | Glass card / floating panel |
| `--glass-radius-lg` | `38px` | Glass dialog (proven value) |
| `--glass-radius-pill` | `9999px` | Toast, floating nav, glass pill button |
| `--glass-shadow-sm` | `0 4px 16px rgba(0,0,0,0.12)` | Small floating glass |
| `--glass-shadow` | `0 8px 32px rgba(0,0,0,0.16)` | Default glass shadow, light |
| `--glass-shadow-dark` | `0 12px 40px rgba(0,0,0,0.6)` | Default glass shadow, dark |
| `--ease` | `cubic-bezier(0.22,1,0.36,1)` | The one ease for everything |
| `--dur-fast` | `0.22s` | Hover, focus, small transitions |
| `--dur-glass` | `0.28s` | Glass entrance |
| `--dur-slow` | `0.32s` | Large transitions |

Glass gets a soft diffuse shadow because it has no solid fill to lift it off the page. Solid surfaces (the base) stay flat with a 1px border and almost no shadow.

## 3. Typography

A plain neutral sans — the glass is the star, the type stays quiet.

- **Body / headings: Inter**, antialiased. (Any clean system sans works; Inter is the recommended default.)
- Scale: Display 40px/1.1/700 · Title 28px/1.2/700 · Heading 20px/1.3/600 · Body 16px/1.5/400 · Caption 13px/1.4/400. Emphasis is one weight step up (400→500), never a size change.
- Text on glass always uses the base foreground tokens (`--fg` / `--muted-fg`). If text ever feels low-contrast on glass, raise the tint to `--glass-bg-strong` (0.75) — never change the text color.
- Mono for code/tables: `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`.

## 4. Radii, spacing, motion

- **Glass radii (deliberately large — roundness is part of what reads as "liquid"):** 16px popover · 24px card/panel · 38px dialog · pill toasts/nav. Solid surfaces in the base stay small (8–14px).
- **Spacing:** 12px between adjacent controls, 24px between groups; glass dialog padding 28–32px; hit targets ≥36px.
- **Motion:** ease `cubic-bezier(0.22,1,0.36,1)`; hover/focus 0.22s; glass entrance 0.28s. Glass entrance (proven): `opacity 0 + scale 0.92 (+ translateY 8px for dialogs) → opacity 1 + scale 1`. Exit: `opacity 0 + scale 0.96`, 0.18s. Hover lift on glass cards `translateY(-2px) scale(1.01)`; tap `scale(0.98)`. Glass button "swell" on hover: `scale(1.02)` + slight brighten. Honor `prefers-reduced-motion` (collapse durations to `0.01ms`).
- **Focus:** visible 3px ring at 50% `--ring` on every interactive element.
- **Backdrop-filter gotchas:** always include `-webkit-backdrop-filter` (Safari). Never put `filter` / `transform` / `overflow: hidden` on an ancestor of a `position: fixed` glass element — it breaks the fixed positioning and the backdrop sampling; fixed glass (dialog, toast, floating nav) must be a direct child of `<body>`. `backdrop-filter` is skipped by very old browsers; the tint + border still render, so the design degrades gracefully to a bordered translucent panel. Don't animate `backdrop-filter` itself (it is expensive); animate `opacity` / `transform` only.
- **Specular rim (what sells the glass):** light enters from top-left — `--glass-highlight` layers a bright inset top edge, a fainter inset left edge, and a shaded inset bottom edge. A uniform 1px border alone reads as a translucent card, not glass. Keep the rim asymmetric; never glow all four sides equally.
- **Adaptive tint:** tint opacity follows backdrop luminance, not theme alone — over a bright/busy backdrop raise fill toward `--glass-bg-strong` (0.75) or darken the dim layer; over a calm dark backdrop 0.6 is enough. Judge text contrast at the brightest area behind the pane, not the average; if body text cannot hold ≥4.5:1 there, the surface goes solid.
- **Edge distortion:** real liquid glass bends the backdrop most at the rim and least at the centre. The CSS approximation is the specular rim + saturate boost; true refraction is optional (§5.8) and never load-bearing for legibility.
- **Performance budget:** `backdrop-filter` cost scales with area — keep total glass area small (floating surfaces only, never full-screen panes), one frosted layer per view (no glass on glass), no animating the filter, `will-change` sparingly and only on measured jank. Under `prefers-reduced-transparency: reduce` glass becomes solid fill; under `prefers-contrast: more` rim/border strengthen toward `--fg`.

## 5. Component patterns (concrete CSS)

Base layer: `body{background:var(--bg);color:var(--fg);font-family:"Inter",system-ui,sans-serif;-webkit-font-smoothing:antialiased}`. The one shared glass class every component builds on:

```css
.glass{background:var(--glass-bg);
  -webkit-backdrop-filter:blur(var(--glass-blur)) saturate(var(--glass-saturate));
  backdrop-filter:blur(var(--glass-blur)) saturate(var(--glass-saturate));
  border:1px solid var(--glass-border);
  box-shadow:var(--glass-shadow), var(--glass-highlight)}
.dark .glass{box-shadow:var(--glass-shadow-dark), var(--glass-highlight)}
```

### 5.1 Glass card (GlassCard — frosted, holds content over a backdrop)

```css
.glass-card{border-radius:var(--glass-radius);padding:24px}
.glass-card h3{margin:0 0 4px;font-size:20px;line-height:1.3;font-weight:600}
.glass-card p{margin:0;color:var(--muted-fg);font-size:14px;line-height:1.5}
```

### 5.2 Glass dialog (GlassDialog — rises over the page, page dims and waits)

```css
.glass-overlay{position:fixed;inset:0;background:var(--glass-dim);z-index:100;
  display:flex;align-items:center;justify-content:center;padding:24px;
  opacity:0;pointer-events:none;transition:opacity .22s var(--ease)}
.glass-overlay.open{opacity:1;pointer-events:auto}
.glass-dialog{border-radius:var(--glass-radius-lg);padding:28px 32px;
  width:100%;max-width:560px;max-height:85vh;overflow:auto;
  transform:scale(.92) translateY(8px);opacity:0;
  transition:transform var(--dur-glass) var(--ease),opacity var(--dur-glass) var(--ease)}
.glass-overlay.open .glass-dialog{transform:scale(1) translateY(0);opacity:1}
.glass-dialog h2{margin:0 0 4px;font-size:28px;line-height:1.2;font-weight:700}
.glass-dialog .sub{color:var(--muted-fg);font-size:14px;line-height:1.5;margin:0 0 20px}
.glass-dialog .actions{display:flex;gap:12px;justify-content:flex-end;margin-top:24px}
```

### 5.3 Glass popover / menu (GlassPopover, GlassMenu, GlassDropdownMenu — unfolds from its button)

```css
.glass-popover{border-radius:var(--glass-radius-sm);padding:8px;min-width:200px;
  box-shadow:var(--glass-shadow-sm), var(--glass-highlight);
  transform:scale(.96) translateY(4px);opacity:0;
  transition:transform .22s var(--ease),opacity .22s var(--ease)}
.glass-popover.open{transform:scale(1) translateY(0);opacity:1}
.glass-popover button{display:flex;width:100%;align-items:center;gap:8px;
  padding:8px 10px;border:0;border-radius:8px;background:transparent;
  color:var(--fg);font:400 14px/1.4 "Inter",sans-serif;cursor:pointer;text-align:left}
.glass-popover button:hover{background:var(--surface-2)}
```

### 5.4 Glass toast (GlassToaster — arrives over the page)

```css
.glass-toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%) translateY(8px);
  z-index:120;border-radius:var(--glass-radius-pill);padding:10px 16px;
  display:flex;align-items:center;gap:8px;font-size:14px;
  box-shadow:var(--glass-shadow-sm), var(--glass-highlight);
  opacity:0;pointer-events:none;transition:transform .28s var(--ease),opacity .28s var(--ease)}
.glass-toast.show{transform:translateX(-50%) translateY(0);opacity:1;pointer-events:auto}
```

### 5.5 Floating glass nav / dock (GlassButtonGroup as a dock)

```css
.glass-dock{position:fixed;left:50%;bottom:20px;transform:translateX(-50%);z-index:90;
  border-radius:var(--glass-radius-pill);padding:6px;display:flex;gap:4px;
  box-shadow:var(--glass-shadow), var(--glass-highlight)}
.glass-dock button{display:inline-flex;align-items:center;gap:6px;height:36px;
  padding:0 14px;border:0;border-radius:9999px;background:transparent;
  color:var(--fg);font:500 14px/1 "Inter",sans-serif;cursor:pointer}
.glass-dock button:hover{background:var(--surface-2)}
.glass-dock button.active{background:var(--primary);color:var(--primary-fg)}
```

### 5.6 Buttons (solid primary first; glass only for secondary actions on glass)

```css
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:10px;border:1px solid transparent;
  font:500 14px/1 "Inter",sans-serif;cursor:pointer;
  background:var(--primary);color:var(--primary-fg);
  transition:all .22s var(--ease)}
.btn:hover{opacity:.9}
.btn:active{transform:scale(.98)}
.btn-glass{background:var(--glass-btn-bg);color:var(--fg);
  border:1px solid var(--glass-border);
  -webkit-backdrop-filter:blur(var(--glass-blur-sm)) saturate(var(--glass-saturate));
  backdrop-filter:blur(var(--glass-blur-sm)) saturate(var(--glass-saturate))}
.btn-glass:hover{transform:scale(1.02);opacity:1}
.btn-glass:active{transform:scale(.98)}
```

### 5.7 Badge, input, tabs, search (glass variants)

```css
.badge-glass{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 8px;font:500 12px/1.4 "Inter",sans-serif;color:var(--fg);
  background:var(--glass-btn-bg);border:1px solid var(--glass-border);
  -webkit-backdrop-filter:blur(var(--glass-blur-sm));backdrop-filter:blur(var(--glass-blur-sm))}
.input-glass{height:36px;width:100%;border-radius:10px;
  background:var(--glass-bg);border:1px solid var(--glass-border);
  padding:0 12px;font:400 14px/1 "Inter",sans-serif;color:var(--fg);
  -webkit-backdrop-filter:blur(var(--glass-blur)) saturate(var(--glass-saturate));
  backdrop-filter:blur(var(--glass-blur)) saturate(var(--glass-saturate))}
.input-glass::placeholder{color:var(--muted-fg)}
.input-glass:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb,var(--ring) 50%,transparent)}
.tabs-glass{display:inline-flex;gap:2px;padding:4px;border-radius:9999px;
  background:var(--glass-bg);border:1px solid var(--glass-border);
  -webkit-backdrop-filter:blur(var(--glass-blur)) saturate(var(--glass-saturate));
  backdrop-filter:blur(var(--glass-blur)) saturate(var(--glass-saturate));
  box-shadow:var(--glass-shadow-sm)}
.tabs-glass button{height:32px;padding:0 14px;border:0;border-radius:9999px;
  background:transparent;color:var(--muted-fg);font:500 14px/1 "Inter",sans-serif;cursor:pointer}
.tabs-glass button.active{background:var(--primary);color:var(--primary-fg)}
```

### 5.8 Optional refraction (Chromium-only enhancement)

True edge refraction can be approximated with an SVG displacement filter referenced from `backdrop-filter`. It is Chromium-only today, so it is progressive enhancement over the frost — feature-detect, keep the blur fallback, and never let legibility depend on it:

```css
@supports (backdrop-filter:url("#glass-refract")) {
  .glass-refract{backdrop-filter:url("#glass-refract") blur(2px) saturate(var(--glass-saturate))}
}
```
```html
<svg width="0" height="0" aria-hidden="true"><filter id="glass-refract">
  <feTurbulence type="fractalNoise" baseFrequency="0.008 0.012" numOctaves="2" seed="7" result="n"/>
  <feDisplacementMap in="SourceGraphic" in2="n" scale="24"/>
</filter></svg>
```

Use only on small floating surfaces (dock, pill nav, toast) — displacement over large areas is a frame-drop and motion-sickness risk; disable under `prefers-reduced-motion` / `prefers-reduced-transparency`. Safari/Firefox simply keep the §5 frost.

## 6. Dark / light handling

- Theme switch is a `.dark` class on `<html>` (default: system preference). All glass tokens are defined twice, `:root` and `.dark`, exactly like the base tokens — components only ever reference the semantic `--glass-*` variables, never a hardcoded `rgba()` value.
- **Light:** white 0.6 tint, `rgba(0,0,0,0.15)` rim, strong top highlight (`rgba(255,255,255,0.65)`). The frost reads clearly because the page behind is white and content shows through the blur.
- **Dark:** near-black `rgba(10,10,10,0.6)` tint, `rgba(255,255,255,0.2)` rim, faint top highlight (`rgba(255,255,255,0.12)`). The glass stays dark — it is a darker pane, not a gray one. The rim and shadow do most of the work here; keep the backdrop behind dark glass busy enough (content, a gradient, an image) or the pane will look like a plain bordered card, which is the correct fallback.
- **Dim:** `rgba(0,0,0,0.3)` in both themes for the dialog overlay. In dark mode over a busy backdrop, `0.45` is allowed.

## 7. liquid-glass verbs → plain-HTML equivalents

The library names its components by verbs. Each maps to a plain-HTML class in this style:

| Verb | liquid-glass component | Plain-HTML equivalent here |
|---|---|---|
| Press | `GlassButton` | `.btn-glass` (swell `scale(1.02)` on hover, `0.98` on tap) |
| Merge | `GlassActionButton` | Two-stage `.btn-glass` with a status label swap (no gooey effect in plain CSS) |
| Travel | `GlassTabs` | `.tabs-glass` with a sliding `.active` pill |
| Flow | `GlassBadge` | `.badge-glass` |
| Drag | `GlassSlideToConfirm` | Range input styled as a glass track + thumb |
| Hold | `GlassCard` | `.glass-card` |
| Share | `GlassButtonGroup` | `.glass-dock` |
| Open / Unfold / Grow | `GlassDropdownMenu` / `GlassPopover` / `GlassMenu` | `.glass-popover` |
| Rise | `GlassDialog` | `.glass-overlay` + `.glass-dialog` |
| Part | `GlassAccordion` | Solid accordion in the base style; glass only if it floats |
| Arrive | `GlassToaster` | `.glass-toast` |
| Turn | `sweepPage` | Full-page transition — skip in plain HTML, or a simple fade |
| Slide / Flip / Tick | `RangeSlider` / `Switch` / `Checkbox` | Solid base controls; glass track only when floating |
| Find | `GlassSearch` | `.input-glass` with a results `.glass-popover` |
| Stretch | `GlassSelect` | Solid select; glass list via `.glass-popover` |

## 8. Do / Don't

**Do**
- Give every glass surface something to blur — content, a gradient band, or an image behind it. No backdrop, no glass effect.
- Keep glass radii large (16/24/38/pill); the roundness is part of what reads as "liquid".
- Use glass only where a surface floats: dialog, popover, toast, floating nav, floating panel, lightbox frame.
- One solid primary action per view; glass buttons are secondary.
- Test both themes: the dark glass tint must stay near-black, the light tint white.
- Honor `prefers-reduced-motion`; keep hit targets ≥36px; focus ring on everything interactive.

**Don't**
- Don't make the page background glass, and don't put glass behind long reading text.
- Don't use glass for data tables, code blocks, or primary buttons.
- Don't stack glass on glass (a glass dialog containing a glass card) — one frosted layer per view; inner surfaces inside a dialog stay solid.
- Don't animate `backdrop-filter` itself (it is expensive); animate `opacity` / `transform` only.
- **Specular rim (what sells the glass):** light enters from top-left — `--glass-highlight` layers a bright inset top edge, a fainter inset left edge, and a shaded inset bottom edge. A uniform 1px border alone reads as a translucent card, not glass. Keep the rim asymmetric; never glow all four sides equally.
- **Adaptive tint:** tint opacity follows backdrop luminance, not theme alone — over a bright/busy backdrop raise fill toward `--glass-bg-strong` (0.75) or darken the dim layer; over a calm dark backdrop 0.6 is enough. Judge text contrast at the brightest area behind the pane, not the average; if body text cannot hold ≥4.5:1 there, the surface goes solid.
- **Edge distortion:** real liquid glass bends the backdrop most at the rim and least at the centre. The CSS approximation is the specular rim + saturate boost; true refraction is optional (§5.8) and never load-bearing for legibility.
- **Performance budget:** `backdrop-filter` cost scales with area — keep total glass area small (floating surfaces only, never full-screen panes), one frosted layer per view (no glass on glass), no animating the filter, `will-change` sparingly and only on measured jank. Under `prefers-reduced-transparency: reduce` glass becomes solid fill; under `prefers-contrast: more` rim/border strengthen toward `--fg`.
- Don't use the WebGL liquid-glass engine for a plain HTML page — the CSS frost is the whole point of this style.
- Don't make refraction (§5.8) required: Chromium-only, small surfaces only, blur fallback always.
- Don't judge glass contrast on the average backdrop — test at its brightest area; fail → solid.

## 9. Standalone starter template (copy-paste)

A glass-forward demo page in this style alone: a gradient backdrop the glass can refract, glass cards over it, a glass dialog, a glass toast, and a floating glass dock. Save as `index.html` and open it. Toggle the theme with the button in the header (or set `class="dark"` on `<html>`).

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Liquid Glass — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#ffffff; --fg:#111111;
  --surface:#ffffff; --surface-2:#f4f4f5; --muted-fg:#71717a;
  --border:#e4e4e7; --primary:#18181b; --primary-fg:#fafafa; --ring:#a1a1aa;
  --glass-bg:rgba(255,255,255,0.6); --glass-bg-strong:rgba(255,255,255,0.75);
  --glass-border:rgba(0,0,0,0.15);
  --glass-highlight:inset 0 1px 0 rgba(255,255,255,0.65),inset 1px 0 0 rgba(255,255,255,0.35),inset 0 -1px 0 rgba(0,0,0,0.08);
  --glass-dim:rgba(0,0,0,0.3);
  --glass-btn-bg:rgba(255,255,255,0.25);
  --glass-blur-sm:8px; --glass-blur:10.25px; --glass-blur-lg:16px;
  --glass-saturate:1.5;
  --glass-radius-sm:16px; --glass-radius:24px; --glass-radius-lg:38px; --glass-radius-pill:9999px;
  --glass-shadow-sm:0 4px 16px rgba(0,0,0,0.12);
  --glass-shadow:0 8px 32px rgba(0,0,0,0.16);
  --ease:cubic-bezier(0.22,1,0.36,1); --dur-fast:0.22s; --dur-glass:0.28s;
}
.dark{
  --bg:#0a0a0a; --fg:#fafafa;
  --surface:#0a0a0a; --surface-2:#18181b; --muted-fg:#a1a1aa;
  --border:#27272a; --primary:#fafafa; --primary-fg:#18181b; --ring:#71717a;
  --glass-bg:rgba(10,10,10,0.6); --glass-bg-strong:rgba(10,10,10,0.75);
  --glass-border:rgba(255,255,255,0.2);
  --glass-highlight:inset 0 1px 0 rgba(255,255,255,0.12),inset 1px 0 0 rgba(255,255,255,0.06),inset 0 -1px 0 rgba(0,0,0,0.35);
  --glass-dim:rgba(0,0,0,0.3);
  --glass-btn-bg:rgba(255,255,255,0.12);
  --glass-shadow:0 12px 40px rgba(0,0,0,0.6);
}
*{border-color:var(--border);box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:"Inter",system-ui,sans-serif;-webkit-font-smoothing:antialiased}
h1,h2,h3{letter-spacing:-0.02em}
.muted{color:var(--muted-fg)}
.backdrop{min-height:100vh;padding-bottom:140px;
  background:
    radial-gradient(560px 320px at 12% 8%, rgba(59,130,246,0.28), transparent 70%),
    radial-gradient(560px 320px at 88% 30%, rgba(236,70,153,0.22), transparent 70%),
    radial-gradient(640px 360px at 55% 85%, rgba(29,226,226,0.18), transparent 70%),
    var(--bg)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:10px;border:1px solid transparent;
  font:500 14px/1 "Inter",sans-serif;cursor:pointer;
  background:var(--primary);color:var(--primary-fg);
  transition:all var(--dur-fast) var(--ease)}
.btn:hover{opacity:.9}
.btn:active{transform:scale(.98)}
.btn-glass{background:var(--glass-btn-bg);color:var(--fg);
  border:1px solid var(--glass-border);
  -webkit-backdrop-filter:blur(var(--glass-blur-sm)) saturate(var(--glass-saturate));
  backdrop-filter:blur(var(--glass-blur-sm)) saturate(var(--glass-saturate))}
.btn-glass:hover{transform:scale(1.02);opacity:1}
.badge-glass{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 8px;font:500 12px/1.4 "Inter",sans-serif;color:var(--fg);
  background:var(--glass-btn-bg);border:1px solid var(--glass-border);
  -webkit-backdrop-filter:blur(var(--glass-blur-sm));backdrop-filter:blur(var(--glass-blur-sm))}
.glass{background:var(--glass-bg);
  -webkit-backdrop-filter:blur(var(--glass-blur)) saturate(var(--glass-saturate));
  backdrop-filter:blur(var(--glass-blur)) saturate(var(--glass-saturate));
  border:1px solid var(--glass-border);
  box-shadow:var(--glass-shadow), var(--glass-highlight)}
.glass-card{border-radius:var(--glass-radius);padding:24px}
.glass-card h3{margin:0 0 4px;font-size:20px;line-height:1.3;font-weight:600}
.glass-card p{margin:0;color:var(--muted-fg);font-size:14px;line-height:1.5}
.glass-overlay{position:fixed;inset:0;background:var(--glass-dim);z-index:100;
  display:flex;align-items:center;justify-content:center;padding:24px;
  opacity:0;pointer-events:none;transition:opacity var(--dur-fast) var(--ease)}
.glass-overlay.open{opacity:1;pointer-events:auto}
.glass-dialog{border-radius:var(--glass-radius-lg);padding:28px 32px;
  width:100%;max-width:560px;transform:scale(.92) translateY(8px);opacity:0;
  transition:transform var(--dur-glass) var(--ease),opacity var(--dur-glass) var(--ease)}
.glass-overlay.open .glass-dialog{transform:scale(1) translateY(0);opacity:1}
.glass-toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%) translateY(8px);
  z-index:120;border-radius:var(--glass-radius-pill);padding:10px 16px;
  display:flex;align-items:center;gap:8px;font-size:14px;
  box-shadow:var(--glass-shadow-sm), var(--glass-highlight);
  opacity:0;pointer-events:none;transition:transform var(--dur-glass) var(--ease),opacity var(--dur-glass) var(--ease)}
.glass-toast.show{transform:translateX(-50%) translateY(0);opacity:1;pointer-events:auto}
.glass-dock{position:fixed;left:50%;bottom:20px;transform:translateX(-50%);z-index:90;
  border-radius:var(--glass-radius-pill);padding:6px;display:flex;gap:4px;
  box-shadow:var(--glass-shadow), var(--glass-highlight)}
.glass-dock button{display:inline-flex;align-items:center;height:36px;padding:0 14px;
  border:0;border-radius:9999px;background:transparent;color:var(--fg);
  font:500 14px/1 "Inter",sans-serif;cursor:pointer}
.glass-dock button:hover{background:var(--surface-2)}
.glass-dock button.active{background:var(--primary);color:var(--primary-fg)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <div class="backdrop">
    <header style="max-width:720px;margin:0 auto;padding:20px 24px;display:flex;justify-content:space-between;align-items:center">
      <strong style="font-size:18px">Liquid Glass</strong>
      <button class="btn btn-glass" id="themeBtn" style="height:32px;padding:0 12px;font-size:13px">切换主题</button>
    </header>
    <main style="max-width:720px;margin:0 auto;padding:24px">
      <span class="badge-glass">Liquid Glass</span>
      <h1 style="font-size:40px;line-height:1.1;margin:16px 0 8px">玻璃漂浮在<br>渐变之上。</h1>
      <p class="muted" style="font-size:16px;line-height:1.5">磨砂、折射、弹簧。玻璃只出现在漂浮的表面上，背景有东西可以折射，玻璃才成立。</p>
      <div style="display:flex;gap:12px;margin-top:24px;flex-wrap:wrap">
        <button class="btn" onclick="openDialog()">打开玻璃弹窗</button>
        <button class="btn btn-glass" onclick="showToast()">弹出玻璃提示</button>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-top:32px">
        <div class="glass glass-card"><h3>玻璃卡片</h3><p>白色 0.6 透明度、10.25px 模糊、1.5 饱和度、24px 圆角。</p></div>
        <div class="glass glass-card"><h3>它需要背景</h3><p>没有渐变或内容可以折射，玻璃就只是一块带边框的半透明面板。</p></div>
      </div>
    </main>
  </div>

  <nav class="glass glass-dock" aria-label="floating nav">
    <button class="active">首页</button><button>组件</button><button>关于</button>
  </nav>

  <div class="glass-overlay" id="overlay" onclick="if(event.target===this)closeDialog()">
    <div class="glass glass-dialog" role="dialog" aria-modal="true">
      <h2 style="font-size:28px;line-height:1.2;margin:0 0 4px">玻璃弹窗</h2>
      <p class="muted" style="font-size:14px;line-height:1.5;margin:0 0 20px">从 92% 缩放升起，页面蒙上 0.3 的暗角，38px 大圆角。点遮罩、按 Esc 或点关闭都能关。</p>
      <div style="display:flex;gap:12px;justify-content:flex-end">
        <button class="btn btn-glass" onclick="closeDialog()">取消</button>
        <button class="btn" onclick="closeDialog();showToast()">确认</button>
      </div>
    </div>
  </div>

  <div class="glass glass-toast" id="toast">已保存 ✓</div>

<script>
const root=document.documentElement;
if(matchMedia('(prefers-color-scheme: dark)').matches)root.classList.add('dark');
document.getElementById('themeBtn').onclick=()=>root.classList.toggle('dark');
const overlay=document.getElementById('overlay');
function openDialog(){overlay.classList.add('open')}
function closeDialog(){overlay.classList.remove('open')}
addEventListener('keydown',e=>{if(e.key==='Escape')closeDialog()});
let toastTimer;
function showToast(){
  const t=document.getElementById('toast');t.classList.add('show');
  clearTimeout(toastTimer);toastTimer=setTimeout(()=>t.classList.remove('show'),2200);
}
</script>
</body>
</html>
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (light + dark), never from a default palette.
2. Give every glass surface a backdrop with content, a gradient, or an image — never glass on a flat void.
3. Glass only where something floats: dialog, popover, toast, floating nav, floating panel.
4. Glass radii 16/24/38/pill; never stack glass on glass.
5. Glass entrance: scale 0.92 → 1, 0.28s, ease `[0.22,1,0.36,1]`; exit 0.18s.
6. Text on glass is always `--fg` / `--muted-fg`; low contrast → raise the tint to `--glass-bg-strong`.
7. Focus ring 3px at 50% ring color; hit targets ≥36px; honor `prefers-reduced-motion`.
8. Include `-webkit-backdrop-filter` everywhere `backdrop-filter` appears; keep fixed glass as a direct child of `<body>`.
9. Test both themes — dark glass must stay near-black (`rgba(10,10,10,0.6)`), light glass white (`rgba(255,255,255,0.6)`).
10. Specular rim asymmetric (top+left light, bottom shade); contrast checked at brightest backdrop area; refraction if used is §5.8 optional enhancement with fallback.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §9 are everything you need to build a page in the liquid-glass style — no other style file is required. The base in §2 is a plain neutral page; swap it for any page style you like.

- **On its own:** start from the starter in §9 and build the whole page in this style.
- **Mixed (optional):** if you want this glass on top of a monochrome Obsidian page, see [recipes/obsidian-plus-glass.md](recipes/obsidian-plus-glass.md). That is one example recipe, not the default — this style works fine with its own plain base.
