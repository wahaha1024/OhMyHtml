# Apple — 光感留白派

> Standalone style in the [html-styles](README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference image: see `assets/10-styles/` (the style’s reference image, 1170×3780).

![Apple — 大留白 · 柔和弥散](assets/10-styles/05-apple.jpg)

## 1. The "Apple" look, in a few sentences

画廊级呼吸留白配合大圆角柔光，让界面像精致器物。画廊浅灰底，纯白 Bento 卡片用 20px 大圆角与柔和弥散影悬浮其上；标题是 SF Pro 紧字距大标题，克制中灰；按钮是全圆胶囊，苹果智蓝只出现在主按钮和开关上。

Use it for: product pages, galleries, feature showcases, Bento-style marketing.
Do **not** use it as-is for: dense data tables, code-heavy tools, or anything needing small radii and hard edges.

## 2. Color palette (exact tokens)

Primary theme — Light-first（原图主题）. These four tokens are exact:

| Token | Value | Role |
|---|---|---|
| `--bg` | `#F5F5F7` | Page background — 画廊浅灰 |
| `--card` | `#FFFFFF` | Card surface — 柔光纯白 |
| `--border` | `#E5E5EA` | Borders — 雾面细边 |
| `--accent` | `#0071E3` | Accent, single focal colour — 苹果智蓝 |
| `--fg` | `#1D1D1F` | Body text |
| `--muted-fg` | `#6E6E73` | Secondary text |

Contrast, primary theme (WCAG): `--fg` on `--bg` 15.46:1, on `--card` 16.83:1; `--muted-fg` on `--bg` 4.66:1, on `--card` 5.07:1 — all ≥ 4.5:1 (AA for body text). `--muted-fg` was adjusted from `#86868B` to `#6E6E73` to reach AA (see ratios below).

### Adapted opposite theme (labelled — NOT from the image)

The image gives one theme only (Light-first（原图主题）). The opposite theme below is an
adaptation for pages that need both themes: same accent, neutrals swapped to the
matching light/dark ramp. Do not cite these values as the image's palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#000000` | Page background (adapted) |
| `--card` | `#1C1C1E` | Card surface (adapted) |
| `--border` | `#38383A` | Borders (adapted) |
| `--accent` | `#0071E3` | Accent — unchanged |
| `--fg` | `#F5F5F7` | Body text (adapted) |
| `--muted-fg` | `#98989D` | Secondary text (adapted) |

## 3. Typography

- **Fonts: SF Pro Display** (`SF PRO · SQUIRCLE · SOFT BLUR · GALLERY`).
- Body / headings: `-apple-system, "SF Pro Display", "Inter", system-ui, sans-serif`; numbers, timestamps and labels: `ui-monospace, SFMono-Regular, Menlo, monospace`.
- Scale: Display 44px/1.05/700 · Title 28px/1.15/700 · Heading 20px/1.25/600 · Body 17px/1.5/400 · Caption 13px/1.4/400
- Large, tight display type with big whitespace around it. Sizes are a starter default; the reference gives SF Pro + tight tracking.
- Headings slightly negative letter-spacing (`-0.02em`); small uppercase labels get positive spacing; numbers are tabular / monospace where the image shows them.
- Note: SF Pro is an Apple system font; outside Apple devices the stack falls back to Inter / system-ui, which is the intended behaviour.

## 4. Signature details

Bento 网格：2 列卡片拼成一块大面板，卡片之间 12px 间距，圆角 20px（小卡 18px）。阴影是极柔的弥散影：`0 12px 32px rgba(0,0,0,.06)`，无硬边。背景可加一层极淡的粉蓝渐变晕染（`radial-gradient`，透明度 ≤0.08），像光落在墙面上。开关是绿色椭圆（True Tone 式），主按钮是全圆胶囊。

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:-apple-system, "SF Pro Display", "Inter", system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#F5F5F7; --card:#FFFFFF; --border:#E5E5EA; --accent:#0071E3;
  --fg:#1D1D1F; --muted-fg:#6E6E73;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:44px;line-height:1.05;letter-spacing:-.02em;margin:16px 0 8px;font-weight:700}
h2{font-size:28px;line-height:1.15;font-weight:700}
h3{font-size:20px;line-height:1.25;font-weight:600}
p{font-size:17px;line-height:1.5}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.bento{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:40px;padding:0 22px;border-radius:9999px;border:1px solid transparent;
  font:500 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:#fff;box-shadow:none;transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:#fff;color:var(--accent);border-color:var(--border)}
.btn-outline:hover{background:var(--bg)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:20px;padding:24px;
  box-shadow:0 12px 32px rgba(0,0,0,.06)}
.bento .card{border-radius:20px}
.switch{width:44px;height:26px;border-radius:9999px;background:#34C759;position:relative;display:inline-block}
.switch::after{content:"";position:absolute;top:3px;right:3px;width:20px;height:20px;border-radius:50%;background:#fff;box-shadow:0 1px 3px rgba(0,0,0,.2)}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:500 12px/1.6 var(--sans);
  background:#fff;color:var(--muted-fg);border:1px solid var(--border)}
.input{height:40px;width:100%;border-radius:12px;border:1px solid var(--border);
  background:#fff;padding:0 12px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
```

- **Button:** `.btn` — accent fill `#0071E3`, white text, **pill (9999px)**, 40px high; `.btn-outline` — white fill, accent text.
- **Card:** `.card` — white fill, 20px radius, **one** soft diffuse shadow `0 12px 32px rgba(0,0,0,.06)`; Bento grid is 2 columns, 12px gap (§4).
- **Badge:** `.badge` — white pill, muted text, 1px `#E5E5EA` border.
- **Input:** `.input` — 40px, white fill, 12px radius; focus ring is the accent at 30%.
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

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Apple — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:-apple-system, "SF Pro Display", "Inter", system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#F5F5F7; --card:#FFFFFF; --border:#E5E5EA; --accent:#0071E3;
  --fg:#1D1D1F; --muted-fg:#6E6E73;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:44px;line-height:1.05;letter-spacing:-.02em;margin:16px 0 8px;font-weight:700}
h2{font-size:28px;line-height:1.15;font-weight:700}
h3{font-size:20px;line-height:1.25;font-weight:600}
p{font-size:17px;line-height:1.5}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.bento{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:40px;padding:0 22px;border-radius:9999px;border:1px solid transparent;
  font:500 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:#fff;box-shadow:none;transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:#fff;color:var(--accent);border-color:var(--border)}
.btn-outline:hover{background:var(--bg)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:20px;padding:24px;
  box-shadow:0 12px 32px rgba(0,0,0,.06)}
.bento .card{border-radius:20px}
.switch{width:44px;height:26px;border-radius:9999px;background:#34C759;position:relative;display:inline-block}
.switch::after{content:"";position:absolute;top:3px;right:3px;width:20px;height:20px;border-radius:50%;background:#fff;box-shadow:0 1px 3px rgba(0,0,0,.2)}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:500 12px/1.6 var(--sans);
  background:#fff;color:var(--muted-fg);border:1px solid var(--border)}
.input{height:40px;width:100%;border-radius:12px;border:1px solid var(--border);
  background:#fff;padding:0 12px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:680px;margin:0 auto;padding:48px 24px">
    <span class="badge">Apple</span>
    <h1 style="font-size:44px">大留白，柔和弥散。</h1>
    <p class="muted">画廊级呼吸留白配合大圆角柔光，让界面像精致器物；主按钮是全圆胶囊。</p>
    <div class="bento" style="margin-top:28px">
    <div class="card"><p class="muted" style="margin:0;font-size:13px">ProMotion</p><p style="margin:4px 0;font-size:32px;font-weight:700">120<span style="font-size:15px;font-weight:500">Hz</span></p><p class="muted" style="margin:0;font-size:13px">Adaptive refresh</p></div>
    <div class="card"><p class="muted" style="margin:0 0 8px;font-size:13px">True Tone</p><span class="switch"></span><p class="muted" style="margin:8px 0 0;font-size:13px">Ambient match</p></div>
    </div>
    <div class="card" style="margin-top:12px;display:flex;align-items:center;justify-content:space-between"><span><span class="muted" style="font-size:13px">Studio Display</span><br><strong>5K Retina · 600 nits</strong></span><button class="btn">Learn more</button></div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim from the image)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
Apple 空间留白风：画廊浅灰 #F5F5F7 底 + 20px 大圆角纯白 Bento 卡片柔和弥散影；SF Pro 紧字距大标题，全圆胶囊按钮 #0071E3。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥36px; honor `prefers-reduced-motion`.
6. Check the page against the original image: [`assets/10-styles/05-apple.jpg`](assets/10-styles/05-apple.jpg).
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Apple style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
