# Arc — 情绪色彩派

> **元数据** — 温度：中性 · 适配媒介：个人工具、仪表盘、带侧栏的应用壳 · 纯 HTML 还原度：≈90%（渐变框与彩影可纯 CSS） · 中文排印：渐变框上不放中文小字；侧栏中文标签字重 500 起，避免低饱和标签压中文

> Standalone style in the [html-styles](README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference image: see `assets/10-styles/` (the style’s reference image, 1170×3780).

![Arc — 情绪色彩 · 柔和边框](assets/10-styles/09-arc.jpg)

## 1. The "Arc" look, in a few sentences

用随空间变换的柔和渐变外框，温柔托住纯白内容窗。雾紫 / 粉蓝渐变作外框与半透侧栏，内嵌 12px 圆角悬浮纯白主视窗；去硬边框，改用彩影与低饱和标签；点缀色是弧光靛紫，只用在进度条、选中态和链接上。

```text
Feels:  a calm room with coloured light; pastel frame, floating white window, soft edges everywhere; emotion as a feature.
Rules:
        - The frame is the colour: `linear-gradient(135deg,#C7B8FF,#B8C8FF 45%,#F5C8E8)` visible ≥12px around the white window.
        - Content window is pure `#FFFFFF`, radius 12px, soft coloured shadow `0 8px 28px rgba(76,91,255,.14)` — never grey.
        - Sidebar is translucent white `rgba(255,255,255,.85)` + `blur(12px)`; nav has no borders, selected is a white pill.
        - Accent `#4C5BFF` only on progress, selected state and links; small accent text uses derived `#3D4BD8`; tags are low-saturation.
        - One family (Plus Jakarta Sans): display 36px/700, body 16px/1.55, ink `#1E1B2E`, muted `#605C78`.
        - Hover lifts 2px into the coloured shadow ≈300ms soft ease; the frame gradient may drift over 12s ≈, content never moves.
Swaps:  none required — Plus Jakarta Sans is open (see §3).
Avoid:  hard dark borders, grey shadows, saturated tag colours, square corners, dense enterprise grids, gradient text.
```

Use it for: creative tools, moodboards, reading lists, calm personal dashboards.
Do **not** use it as-is for: dense dashboards, formal enterprise tools, or anything needing hard edges and strict grids.

## 2. Color palette (exact tokens)

Primary theme — Light-first（原图主题）. These four tokens are exact:

| Token | Value | Role |
|---|---|---|
| `--bg` | `#EDE8FF` | Page background — 雾紫柔彩 |
| `--card` | `#FFFFFF` | Card surface — 悬浮白窗 |
| `--border` | `#D8D2F8` | Borders — 柔光半透 |
| `--accent` | `#4C5BFF` | Accent, single focal colour — 弧光靛紫 |
| `--fg` | `#1E1B2E` | Body text |
| `--muted-fg` | `#605C78` | Secondary text |

Contrast, primary theme (WCAG): `--fg` on `--bg` 14.05:1, on `--card` 16.78:1; `--muted-fg` on `--bg` 5.33:1, on `--card` 6.36:1 — all ≥ 4.5:1 (AA for body text). `--muted-fg` was adjusted from `#6E6A85` to `#605C78` to reach AA (see ratios below).

Measured audit (extract-taste `measure.mjs image`, reference card): mist-violet cluster `#efe7fb` 76.9%, frame cluster `#d8cdef` 10.3%, white window `#fdfdfe` 8%, muted cluster `#bcb8cc` 3.4% — within JPEG tolerance of `#EDE8FF` / `#D8D2F8` / `#FFFFFF`; accent `#4C5BFF` is small-share (progress/selected/links). Tokens stand unchanged.

### Adapted opposite theme (labelled — NOT from the image)

The image gives one theme only (Light-first（原图主题）). The opposite theme below is an
adaptation for pages that need both themes: same accent, neutrals swapped to the
matching light/dark ramp. Do not cite these values as the image's palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#17141F` | Page background (adapted) |
| `--card` | `#211D2E` | Card surface (adapted) |
| `--border` | `#3A3450` | Borders (adapted) |
| `--accent` | `#4C5BFF` | Accent — unchanged |
| `--fg` | `#EDE8FF` | Body text (adapted) |
| `--muted-fg` | `#A49EC2` | Secondary text (adapted) |

## 3. Typography

- **Fonts: Plus Jakarta Sans** (`JAKARTA · PASTEL FRAME · FLOATING · SOFT EDGE`).
- Body / headings: `"Plus Jakarta Sans", "Inter", system-ui, sans-serif`; numbers, timestamps and labels: `ui-monospace, SFMono-Regular, Menlo, monospace`.
- Scale: Display 36px/1.1/700 · Title 24px/1.2/600 · Heading 18px/1.3/600 · Body 16px/1.55/400 · Caption 13px/1.4/400
- Rounded, airy type; one family (Plus Jakarta Sans) throughout. Sizes are a starter default.
- Headings slightly negative letter-spacing (`-0.02em`); small uppercase labels get positive spacing; numbers are tabular / monospace where the image shows them.
- Plus Jakarta Sans (Google Fonts) is the single font for the whole style.

## 4. Signature details

渐变外框：页面或面板容器用 `linear-gradient(135deg, #C7B8FF, #B8C8FF 45%, #F5C8E8)` 作背景，内层白窗留 12px 以上的渐变边可见。侧栏半透：`rgba(255,255,255,.85)` + `backdrop-filter: blur(12px)`，导航项无边框，选中态是白底圆角 pill。彩色圆点组（蓝/粉/橙/绿小圆点）作情绪标签。

**Signature moment — the floating white window in its pastel frame.** A pure-white 12px-radius window suspended inside a mist-violet-to-pink gradient frame, at least 12px of gradient visible on every side, the window's shadow tinted indigo (`rgba(76,91,255,.14)`) so it glows against the colour instead of greying it. The translucent sidebar (`rgba(255,255,255,.85)`, `blur(12px)`) lets the frame colour bleed through; nav items are borderless, the selected one a white pill; small blue/pink/orange/green dots act as mood tags. Remove the frame margin or grey the shadow and it becomes an ordinary white app.

**States & motion.** Hover: card/button `translateY(-2px)`, coloured shadow deepens to `rgba(76,91,255,.22)` ≈300ms. Press: `scale(.98)`, shadow back to base. Focus-visible: 2px accent outline, 2px offset (inputs keep the 25%-accent ring). Selected sidebar item: white pill + ink text; unselected muted on translucent. Disabled: `opacity:.5`, no lift. Motion: soft lifts and an optional 12s frame-gradient drift ≈; window content does not slide. Reduced-motion: no drift, no lift.

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

Derived token `--accent-text: #3D4BD8` (not from the reference): used for small accent text (badge) — 5.50–6.57:1.

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Plus Jakarta Sans", "Inter", system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#EDE8FF; --card:#FFFFFF; --border:#D8D2F8; --accent:#4C5BFF;
  --accent-text:#3D4BD8;
  --fg:#1E1B2E; --muted-fg:#605C78;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:36px;line-height:1.1;letter-spacing:-.01em;margin:16px 0 8px;font-weight:700}
h2{font-size:24px;line-height:1.2;font-weight:600}
h3{font-size:18px;line-height:1.3;font-weight:600}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.frame{background:linear-gradient(135deg, #C7B8FF, #B8C8FF 45%, #F5C8E8);
  border-radius:24px;padding:14px}
.sidebar{background:rgba(255,255,255,.85);
  -webkit-backdrop-filter:blur(12px);backdrop-filter:blur(12px);
  border-radius:16px;padding:12px}
.sidebar a{display:block;padding:8px 12px;border-radius:9999px;color:var(--fg);
  text-decoration:none;font-size:14px}
.sidebar a.active{background:#fff;box-shadow:0 2px 8px rgba(76,91,255,.12)}
.frame-grid{display:grid;grid-template-columns:150px 1fr;gap:14px}
@media (max-width:560px){.frame-grid{grid-template-columns:1fr}}
.dots i{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:6px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:40px;padding:0 20px;border-radius:9999px;border:1px solid transparent;
  font:600 14px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:#fff;box-shadow:0 4px 14px rgba(76,91,255,.3);transition:opacity .2s}
.btn:hover{opacity:.92}
.btn-outline{background:#fff;color:var(--accent);border-color:var(--border);box-shadow:none}
.btn-outline:hover{background:var(--bg)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:12px;padding:24px;
  box-shadow:0 8px 28px rgba(76,91,255,.14)}
.frame .card{box-shadow:0 8px 28px rgba(76,91,255,.14)}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:600 12px/1.6 var(--sans);
  background:rgba(76,91,255,.1);color:var(--accent-text)}
.input{height:40px;width:100%;border-radius:12px;border:1px solid var(--border);
  background:#fff;padding:0 12px;font:400 14px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 25%, transparent)}
.progress{height:4px;border-radius:9999px;background:var(--border)}
.progress i{display:block;height:100%;border-radius:inherit;background:var(--accent)}
.btn{transition:opacity .2s,transform .3s cubic-bezier(.2,.8,.2,1)}
.btn:hover{transform:translateY(-2px)}
.btn:active{transform:scale(.98)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.btn:disabled{opacity:.5;cursor:not-allowed}
.nav-item[aria-selected="true"]{background:#fff;color:var(--fg);border-radius:9999px}
```

- **Button:** `.btn` — accent fill `#4C5BFF`, white text, **pill (9999px)**, 40px high, soft accent shadow `0 4px 14px rgba(76,91,255,.3)`; `.btn-outline` — white fill, accent text.
- **Card:** `.card` — white fill, 12px radius, soft shadow `0 8px 28px rgba(76,91,255,.14)`; `.frame` is the 24px gradient outer frame (§4).
- **Badge:** `.badge` — accent-tinted pill (10% accent fill), accent text.
- **Input:** `.input` — 40px, white fill, 12px radius; focus ring is the accent at 25%.
## 6. Dark / light handling

- Theme switch is a `.dark` class on `<html>` (default: system preference). Tokens are defined twice — `:root` for the primary theme in §2 and `.dark` (or `:root` swapped) for the adapted opposite theme. Components only ever reference the semantic `--bg` / `--card` / `--border` / `--accent` / `--fg` / `--muted-fg` variables, never a hardcoded hex.
- The adapted theme in §2 is labelled as adapted: same accent, neutrals swapped. Check contrast in both themes before shipping — the accent on the adapted background must still pass for text-sized use; if it does not, darken/lighten the accent only for that theme and note it in the page, never silently change the primary tokens.
- Honor `prefers-reduced-motion` (collapse durations to `0.01ms`).

## 7. Do / Don't

**Do**
- Start from the §2 token block, never from a default palette.
- Use the accent sparingly — one focal colour, one primary action per view.
- Keep the signature detail from §4 visible in every page (it is what makes this style recognisable).
- Test both themes; hit targets ≥36px; focus ring on every interactive element.

**Don't**
- Don't add a second brand hue, a drop shadow the image forbids, or a radius the style forbids (see §4/§5).
- Don't use the accent for static body text.
- Don't stack the signature effect on every surface — one focal surface per view, the rest quiet.

### Application — reading-list empty state (not in the reference)

Inside the pastel frame, a white window (12px radius, indigo-tinted shadow) holding a centred empty state: 3 mood dots (blue/pink/orange, 10px), heading 20px/700 `Nothing saved yet`, muted 15px line, one accent pill button (9999px, `0 4px 14px rgba(76,91,255,.3)` shadow). Sidebar translucent with 1 white-pill selected item. No illustration, no hard border. Check: frame margin ≥12px, shadow tinted not grey, accent only on the pill.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Arc — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Plus Jakarta Sans", "Inter", system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#EDE8FF; --card:#FFFFFF; --border:#D8D2F8; --accent:#4C5BFF;
  --accent-text:#3D4BD8;
  --fg:#1E1B2E; --muted-fg:#605C78;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:36px;line-height:1.1;letter-spacing:-.01em;margin:16px 0 8px;font-weight:700}
h2{font-size:24px;line-height:1.2;font-weight:600}
h3{font-size:18px;line-height:1.3;font-weight:600}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.frame{background:linear-gradient(135deg, #C7B8FF, #B8C8FF 45%, #F5C8E8);
  border-radius:24px;padding:14px}
.sidebar{background:rgba(255,255,255,.85);
  -webkit-backdrop-filter:blur(12px);backdrop-filter:blur(12px);
  border-radius:16px;padding:12px}
.sidebar a{display:block;padding:8px 12px;border-radius:9999px;color:var(--fg);
  text-decoration:none;font-size:14px}
.sidebar a.active{background:#fff;box-shadow:0 2px 8px rgba(76,91,255,.12)}
.frame-grid{display:grid;grid-template-columns:150px 1fr;gap:14px}
@media (max-width:560px){.frame-grid{grid-template-columns:1fr}}
.dots i{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:6px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:40px;padding:0 20px;border-radius:9999px;border:1px solid transparent;
  font:600 14px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:#fff;box-shadow:0 4px 14px rgba(76,91,255,.3);transition:opacity .2s}
.btn:hover{opacity:.92}
.btn-outline{background:#fff;color:var(--accent);border-color:var(--border);box-shadow:none}
.btn-outline:hover{background:var(--bg)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:12px;padding:24px;
  box-shadow:0 8px 28px rgba(76,91,255,.14)}
.frame .card{box-shadow:0 8px 28px rgba(76,91,255,.14)}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:600 12px/1.6 var(--sans);
  background:rgba(76,91,255,.1);color:var(--accent-text)}
.input{height:40px;width:100%;border-radius:12px;border:1px solid var(--border);
  background:#fff;padding:0 12px;font:400 14px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 25%, transparent)}
.progress{height:4px;border-radius:9999px;background:var(--border)}
.progress i{display:block;height:100%;border-radius:inherit;background:var(--accent)}
.btn{transition:opacity .2s,transform .3s cubic-bezier(.2,.8,.2,1)}
.btn:hover{transform:translateY(-2px)}
.btn:active{transform:scale(.98)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.btn:disabled{opacity:.5;cursor:not-allowed}
.nav-item[aria-selected="true"]{background:#fff;color:var(--fg);border-radius:9999px}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:680px;margin:0 auto;padding:48px 24px">
    <div class="frame">
    <div class="frame-grid">
    <nav class="sidebar"><a class="active" href="#">Design Inspo</a><a href="#">Moodboard</a><a href="#">Reading List</a><p style="margin:16px 0 0;padding:0 12px"><span class="dots"><i style="background:#4C5BFF"></i><i style="background:#F5A8C8"></i><i style="background:#F5C86B"></i><i style="background:#7ED3A8"></i></span></p></nav>
    <div class="card"><span class="badge">Arc</span><h1 style="font-size:28px;margin:12px 0 6px">Calm space for creative flow.</h1><p class="muted" style="font-size:14px">Soft tinted chrome frames the page without competing for focus.</p><div class="progress" style="margin-top:16px"><i style="width:35%"></i></div></div>
    </div>
    </div>
    <p class="muted" style="margin-top:16px;font-size:14px">情绪色彩，柔和边框：雾紫 / 粉蓝渐变作外框，内嵌 12px 圆角悬浮纯白主视窗。</p>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
Arc 情绪色彩风：柔和雾紫/粉蓝渐变作外框与半透侧栏，内嵌 12px 圆角悬浮纯白主视窗；去硬边框改用彩影与低饱和标签，点缀 #4C5BFF。
规则：渐变外框每边露出 ≥12px，白窗阴影带靛紫色 rgba(76,91,255,.14) 不用灰影；侧栏半透毛玻璃、选中是白 pill，点缀色只在进度/选中/链接，小字 #3D4BD8。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥36px; honor `prefers-reduced-motion`.
6. Check the page against the original image: [`assets/10-styles/09-arc.jpg`](assets/10-styles/09-arc.jpg).
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Signature moment (§4): pastel frame ≥12px around the white window, indigo-tinted shadow, translucent sidebar with white-pill selection.
9. States per §4 (soft 2px lift, scale(.98) press); Application empty state (§7) keeps frame + tinted shadow, no hard borders.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Arc style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
