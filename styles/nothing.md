# Nothing — 点阵机械派

> **元数据** — 温度：大胆 · 适配媒介：硬件感展示、状态/仪表页、发布页 · 纯 HTML 还原度：≈85%（NDot 换 Silkscreen） · 中文排印：点阵体只管英文与数字；中文标题用粗黑体，红点仍只出现一处

> Standalone style in the [html-styles](README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference image: see `assets/10-styles/` (the style’s reference image, 1170×3780).

![Nothing — 点阵像素 · 机械感](assets/10-styles/08-nothing.jpg)

## 1. The "Nothing" look, in a few sentences

复古点阵像素碰撞极简黑白红，像一块透明机械腕表。哑黑底配点阵网格，标题与数字用像素点阵体；圆形与胶囊模块化卡片，高对比圆角模块；全屏仅黑、白与标志性红点——红只出现在一个地方：状态点、录音点、进度弧。

```text
Feels:  a transparent mechanical watch; matte black, dot matrix, one red dot; hardware, not software.
Rules:
        - Ground `#0A0A0A` (89.8% of the card), modules `#141414`, dotted edge `#2A2A2A`; white `#FAFAFA` type, muted `#A1A1A1`.
        - Pixel type (Silkscreen stand-in) is display-only: headings and big numbers; body copy is Inter 15px/1.6, never pixel.
        - Red `#D71921` appears in exactly 1 place per view — an 8px status/recording dot or progress arc, nothing else.
        - Modules are circles and capsules: radius 20px cards, 9999px pills, over a 14px dot-matrix grid at 14% white.
        - Primary button is inverted white fill, black text, capsule, 40px; outline variant is transparent with 1px `#2A2A2A`.
        - The red dot breathes on a 2s pulse; everything else is still — press is `scale(.97)` ≈, no slides.
Swaps:  NDot (proprietary) → Silkscreen, display-only (see §3).
Avoid:  pixel type for body text, red fills/banners, a second colour, drop shadows, square modules, photographic gradients.
```

Use it for: hardware / phone product pages, modular dashboards, LED-style widgets.
Do **not** use it as-is for: formal docs, finance, or long-form reading (pixel type is display-only).

## 2. Color palette (exact tokens)

Primary theme — Dark-first（原图主题）. These four tokens are exact:

| Token | Value | Role |
|---|---|---|
| `--bg` | `#0A0A0A` | Page background — 哑光墨黑 |
| `--card` | `#141414` | Card surface — 机械暗壳 |
| `--border` | `#2A2A2A` | Borders — 点阵刻边 |
| `--accent` | `#D71921` | Accent, single focal colour — 机械猩红 |
| `--fg` | `#FAFAFA` | Body text |
| `--muted-fg` | `#A1A1A1` | Secondary text |

Contrast, primary theme (WCAG): `--fg` on `--bg` 18.97:1, on `--card` 17.65:1; `--muted-fg` on `--bg` 7.66:1, on `--card` 7.13:1 — all ≥ 4.5:1 (AA for body text).

Measured audit (extract-taste `measure.mjs image`, reference card): ground `#0a0a0a` 89.8% (exact token), shell/border cluster `#252222` 4.8% + `#403b3c` 3.5% (the `#141414` card and `#2A2A2A` dotted edge averaged with white type), muted cluster `#776a6b` 1.9%. Red `#D71921` is a single-dot share and does not cluster — correct by design. Tokens stand unchanged.

### Adapted opposite theme (labelled — NOT from the image)

The image gives one theme only (Dark-first（原图主题）). The opposite theme below is an
adaptation for pages that need both themes: same accent, neutrals swapped to the
matching light/dark ramp. Do not cite these values as the image's palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#FAFAFA` | Page background (adapted) |
| `--card` | `#FFFFFF` | Card surface (adapted) |
| `--border` | `#E5E5E5` | Borders (adapted) |
| `--accent` | `#D71921` | Accent — unchanged |
| `--fg` | `#0A0A0A` | Body text (adapted) |
| `--muted-fg` | `#737373` | Secondary text (adapted) |

## 3. Typography

- **Fonts: NDot / Geist Pixel** (`NDOT PIXEL · GLYPH LED · RED + B&W · MODULAR`).
- Body / headings: `"Inter", system-ui, sans-serif` (regular sans — **never pixel type for body copy**); numbers, timestamps and big display figures: `"Silkscreen", "Geist Pixel", ui-monospace, monospace` (pixel type, display-only).
- Scale: Display 32px/1.2/700 (pixel, headings/numbers only) · Title 22px/1.25/600 · Heading 16px/1.4/600 · Body 15px/1.6/400 (regular sans) · Caption 12px/1.4/400
- Pixel type is display-only (headings, big numbers). Body copy is regular sans — never pixel type.
- Headings slightly negative letter-spacing (`-0.02em`); small uppercase labels get positive spacing; numbers are tabular / monospace where the image shows them.
- Note: NDot is Nothing's proprietary pixel font; the starter uses Silkscreen (Google Fonts) as a pixel-type stand-in. Pixel type is display-only — headings and big numbers only. Body copy is Inter (see `--sans`); the old file set `--sans` to Silkscreen, which made body text pixelated — fixed.

## 4. Signature details

点阵网格：背景 `radial-gradient(rgba(255,255,255,.14) 1px, transparent 1.4px)`，`background-size: 14px 14px`。像素标题：NDot 风格点阵字（本文件用 Google Fonts 的 Silkscreen 作近似替代，见 §3）。红点：8px 实心圆 `#D71921`，可加呼吸动画。模块卡片：大圆角（20px）+ 1px 点阵刻边，内部数字用像素体大号显示。

**Signature moment — the glyph module with one red dot.** A capsule/20px-radius `#141414` module on the 14px dot grid, its dotted 1px edge echoing the background matrix, holding one huge pixel-type number (Silkscreen, white) and a small muted Inter label — and a single 8px `#D71921` dot, breathing on the 2s pulse, as the only colour on the screen. The restraint is the signature: add a second red element or set the label in pixel type and it collapses into a generic retro theme. Dot grid, module, pixel number, one red dot — in that order.

**States & motion.** Hover: module border brightens from `#2A2A2A` to `rgba(255,255,255,.35)` ≈, fill unchanged. Press: `scale(.97)` ≈120ms. Focus-visible: 2px red outline, 3px offset — focus is the one place red may multiply, and only while focused. Selected pill/tab: white fill, black text (the inverted pattern); unselected stays transparent. Disabled: `opacity:.4`, red dot stops pulsing and greys to muted. Motion: the 2s dot pulse and press scale only; numbers change by stepping, not counting tweens ≈. Reduced-motion: dot static.

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Inter", system-ui, sans-serif; --pixel:"Silkscreen", "Geist Pixel", ui-monospace, monospace; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#0A0A0A; --card:#141414; --border:#2A2A2A; --accent:#D71921;
  --fg:#FAFAFA; --muted-fg:#A1A1A1;
}
body{margin:0;background-color:var(--bg);color:var(--fg);
  background-image:radial-gradient(rgba(255,255,255,.14) 1px, transparent 1.4px);
  background-size:14px 14px;
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-family:var(--pixel);font-size:32px;line-height:1.2;margin:16px 0 8px;font-weight:700}
h2{font-family:var(--pixel);font-size:22px;line-height:1.25;font-weight:700}
h3{font-size:16px;line-height:1.4;font-weight:600}
.pixel{font-family:var(--pixel)}
p{font-size:15px;line-height:1.6}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.dots{border:1px solid var(--border);border-radius:20px}
.dot{width:8px;height:8px;border-radius:50%;background:var(--accent);display:inline-block}
.dot.pulse{animation:pulse 2s infinite}
.eq{display:inline-flex;gap:3px;align-items:flex-end;margin-left:auto}
.eq i{width:4px;background:var(--accent);border-radius:2px}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.35}}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:40px;padding:0 20px;border-radius:9999px;border:1px solid transparent;
  font:600 14px/1 var(--sans);cursor:pointer;box-shadow:none;
  background:#FAFAFA;color:#0A0A0A;transition:opacity .2s}
.btn:hover{opacity:.85}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border)}
.btn-outline:hover{background:var(--card)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:20px;padding:20px;box-shadow:none}
.card.mod{border-radius:20px}
.card.pill{border-radius:9999px}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:600 12px/1.6 var(--sans);
  background:transparent;color:var(--fg);border:1px solid var(--border)}
.input{height:40px;width:100%;border-radius:9999px;border:1px solid var(--border);
  background:var(--card);padding:0 16px;font:400 14px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px rgba(215,25,33,.4)}
.progress{height:4px;border-radius:9999px;background:var(--border)}
.progress i{display:block;height:100%;border-radius:inherit;background:var(--accent)}
.btn{transition:opacity .2s,transform .12s ease-out}
.btn:active{transform:scale(.97)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.pill[aria-selected="true"]{background:var(--fg);color:var(--bg)}
```

- **Button:** `.btn` — **white fill, black text**, capsule (9999px), 40px high; `.btn-outline` — transparent with a 1px `#2A2A2A` border.
- **Card:** `.card` — `#141414` fill, 1px `#2A2A2A` border, 20px radius, **no shadow**; `.card.pill` is the capsule variant (9999px).
- **Badge:** `.badge` — transparent capsule, white text, 1px border.
- **Input:** `.input` — 40px, card fill, capsule (9999px); focus ring is red at 40%.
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

### Application — recording empty state (not in the reference)

A 480px-max capsule module (`#141414`, 9999px radius, dotted edge) on the dot grid: pixel-type `00:00` at 40px white, Inter label `No recordings yet` muted 14px, the single 8px red dot pulsing beside it, one inverted white capsule button `Start`. No waveform illustration, no red banner. Check: pixel type only on the number, exactly 1 red element, body text Inter.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Nothing — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Silkscreen:wght@400;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Inter", system-ui, sans-serif; --pixel:"Silkscreen", "Geist Pixel", ui-monospace, monospace; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#0A0A0A; --card:#141414; --border:#2A2A2A; --accent:#D71921;
  --fg:#FAFAFA; --muted-fg:#A1A1A1;
}
body{margin:0;background-color:var(--bg);color:var(--fg);
  background-image:radial-gradient(rgba(255,255,255,.14) 1px, transparent 1.4px);
  background-size:14px 14px;
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-family:var(--pixel);font-size:32px;line-height:1.2;margin:16px 0 8px;font-weight:700}
h2{font-family:var(--pixel);font-size:22px;line-height:1.25;font-weight:700}
h3{font-size:16px;line-height:1.4;font-weight:600}
.pixel{font-family:var(--pixel)}
p{font-size:15px;line-height:1.6}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.dots{border:1px solid var(--border);border-radius:20px}
.dot{width:8px;height:8px;border-radius:50%;background:var(--accent);display:inline-block}
.dot.pulse{animation:pulse 2s infinite}
.eq{display:inline-flex;gap:3px;align-items:flex-end;margin-left:auto}
.eq i{width:4px;background:var(--accent);border-radius:2px}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.35}}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:40px;padding:0 20px;border-radius:9999px;border:1px solid transparent;
  font:600 14px/1 var(--sans);cursor:pointer;box-shadow:none;
  background:#FAFAFA;color:#0A0A0A;transition:opacity .2s}
.btn:hover{opacity:.85}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border)}
.btn-outline:hover{background:var(--card)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:20px;padding:20px;box-shadow:none}
.card.mod{border-radius:20px}
.card.pill{border-radius:9999px}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:600 12px/1.6 var(--sans);
  background:transparent;color:var(--fg);border:1px solid var(--border)}
.input{height:40px;width:100%;border-radius:9999px;border:1px solid var(--border);
  background:var(--card);padding:0 16px;font:400 14px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px rgba(215,25,33,.4)}
.progress{height:4px;border-radius:9999px;background:var(--border)}
.progress i{display:block;height:100%;border-radius:inherit;background:var(--accent)}
.btn{transition:opacity .2s,transform .12s ease-out}
.btn:active{transform:scale(.97)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.pill[aria-selected="true"]{background:var(--fg);color:var(--bg)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:680px;margin:0 auto;padding:48px 24px">
    <span class="badge">Nothing</span>
    <h1 class="pixel" style="font-size:40px">NOTHING</h1>
    <p class="muted">复古点阵像素碰撞极简黑白红，像一块透明机械腕表；红只出现在一个地方。</p>
    <div class="dots" style="border:1px solid var(--border);border-radius:20px;padding:20px;margin-top:24px;display:grid;grid-template-columns:1fr 1fr;gap:12px">
    <div class="card mod"><p class="muted mono" style="margin:0;font-size:11px">LONDON · GMT</p><p class="pixel" style="margin:6px 0;font-size:32px">10:42</p><p style="margin:0;font-size:12px;color:var(--muted-fg)">GLYPH ON <span class="dot pulse" style="float:right"></span></p></div>
    <div class="card mod"><p class="muted mono" style="margin:0;font-size:11px">POWER</p><p class="pixel" style="margin:6px 0;font-size:32px">84%</p><p style="margin:0;font-size:12px;color:var(--muted-fg)">84% PWR</p></div>
    </div>
    <div class="card pill" style="margin-top:12px;display:flex;align-items:center;gap:10px"><span class="dot"></span><span class="mono" style="font-size:13px">VOICE MEMO · 00:48</span><span class="eq"><i style="height:8px"></i><i style="height:14px"></i><i style="height:6px"></i><i style="height:12px"></i></span></div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
Nothing 点阵机械风：哑黑 #0A0A0A 底配点阵网格，标题与数字用像素点阵体；圆形/胶囊模块化卡片，全屏仅黑、白与标志性红点 #D71921。
规则：像素体只给标题和大数字，正文 Inter；红 #D71921 全屏只出现 1 处 8px 点；模块是圆/胶囊+14px 点阵底，动效只有红点 2s 呼吸与按压 scale(.97)。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥36px; honor `prefers-reduced-motion`.
6. Check the page against the original image: [`assets/10-styles/08-nothing.jpg`](assets/10-styles/08-nothing.jpg).
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Signature moment (§4): dot grid + capsule module + pixel number + exactly 1 breathing red dot.
9. States per §4 (border-brighten hover, inverted selected pill, red focus only while focused); Application empty state (§7) keeps pixel type display-only.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Nothing style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
