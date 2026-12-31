# Halftone — 半调网点弧

> **元数据** — 温度：中性 · 适配媒介：品牌页、文化/展览页、印刷感讲解 · 纯 HTML 还原度：≈90%（网点为径向渐变圆点近似） · 中文排印：深绿标题配暖灰底先查对比；赭石小字用加深值

> Standalone style in the [OhMyHtml](../README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference palette (exact): `#BCB7B1` · `#ABA6A0` · `#364838` · `#C08948` · `#DFD3C3`

## 1. The "Halftone" look, in a few sentences

暖灰底上，一道半调网点弧扫过：深绿大网点、赭石中网点、奶油小网点，点径随弧带逐级变化，像老印刷品的网屏。深绿是文字与骨架，赭石是唯一的暖色动作；整个画面是灰、绿、赭的克制三重奏。

```text
Feels:  an old print halftone screen; deep-green and ochre dots swelling and shrinking across warm grey.
Rules:
        - Warm grey ground `#BCB7B1`, cream cards `#DFD3C3`, border grey `#ABA6A0` — palette exact.
        - The arc is halftone dots at three sizes: cream small dots outer, ochre medium, deep green `#364838` large inner, masked into concentric bands.
        - Deep green is text and structure; ochre `#C08948` is the single warm action (near-black text on it, never white).
        - Radius 10px, flat, 1px grey borders; dot texture only on the arc surface, cards stay clean cream.
        - Ochre small text uses derived `#5E420F` (raw ochre is 1.53:1 on the grey ground); muted text is derived `#48443E`.
        - Hover deepens green/ochre flatly; dots never move, blur or scale.
Swaps:  print halftone screen → layered `radial-gradient` dot grids at different sizes + radial masks.
Avoid:  smooth gradients, saturated colours, pure white/black, dots behind body text, a second warm hue.
```

Use it for: brand pages, culture/exhibition pages, print-flavoured explainers, portfolios.
Do **not** use it as-is for: bright SaaS UI, dense dashboards, or anything needing saturated colour.

## 2. Color palette (exact tokens)

Primary theme — Light-first（原图主题）. The five palette colours are exact; muted, accent-text and on-accent colours are derived and labelled as such.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#BCB7B1` | Page background — 暖灰 |
| `--card` | `#DFD3C3` | Card surface — 奶油纸 |
| `--border` | `#ABA6A0` | Borders — 中暖灰 |
| `--accent` | `#C08948` | Accent, single focal colour — 赭石 |
| `--accent-text` | `#5E420F` | Accent as small text (derived, darkened ochre) |
| `--accent-2` | `#364838` | Secondary / structure — 深绿 |
| `--fg` | `#364838` | Body text — 深绿 |
| `--muted-fg` | `#48443E` | Secondary text (derived, darkened warm grey) |
| `--on-accent` | `#26221C` | Text on accent fill (derived warm near-black) |

Contrast, primary theme (WCAG): `--fg` on `--bg` 4.93:1, on `--card` 6.65:1; `--muted-fg` on `--bg` 4.86:1, on `--card` 6.56:1 — all ≥ 4.5:1 (AA for body text). `--muted-fg` was adjusted from palette grey `#ABA6A0` (1.21:1 on `--bg`, fails AA) to derived `#48443E`; `#ABA6A0` remains the border colour only. Raw ochre as text is 1.53:1 on `--bg`, so small ochre text uses `--accent-text` `#5E420F` (4.66:1 on `--bg`, 6.30:1 on `--card`); `--on-accent` on `--accent` is 5.21:1 (white on ochre would be 3.04:1 — never use it).

### Adapted opposite theme (labelled — NOT from the reference)

The reference gives one theme only (light warm grey). The dark theme below is an adaptation: deep green darkens into the ground, cream becomes text, ochre stays the accent. Do not cite these values as the reference palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#232E24` | Page background — 深绿黑 (adapted) |
| `--card` | `#2F3D30` | Card surface (adapted) |
| `--border` | `#4A5A4C` | Borders (adapted) |
| `--accent` | `#C08948` | Accent — 赭石, unchanged |
| `--accent-text` | `#D8A65E` | Accent as small text (adapted, lightened ochre) |
| `--accent-2` | `#BCB7B1` | Secondary — 暖灰 (palette) |
| `--fg` | `#DFD3C3` | Body text — 奶油 (palette) |
| `--muted-fg` | `#BCB7B1` | Secondary text — 暖灰 (palette) |
| `--on-accent` | `#232E24` | Text on accent fill (= `--bg`) |

Adapted contrast: `--fg` on `--bg` 9.57:1, on `--card` 7.78:1; `--muted-fg` on `--bg` 7.09:1, on `--card` 5.76:1; `--accent-text` on `--bg` 6.41:1, on `--card` 5.21:1; `--on-accent` on `--accent` 4.65:1 — all ≥ 4.5:1.

## 3. Typography

- **Fonts: Archivo + mono labels** (`HALFTONE SCREEN · DEEP GREEN · OCHRE`).
- Headings/body: `"Archivo", "Inter", -apple-system, system-ui, sans-serif`; labels/numbers: `ui-monospace, Menlo, monospace`, uppercase, letterspaced.
- Scale: Display 44px/1.05/700 · Title 28px/1.15/700 · Heading 20px/1.25/600 · Body 16px/1.65/400 · Caption 13px/1.5/400
- Deep-green display type on warm grey is the print signal; keep weights 600–700 so green holds contrast at size.
- Note: Archivo is an open substitute; the reference card shows only a small sans label, so the stack is a starter default.

## 4. Signature details

半调网点弧：`.halftone-arc` 三层网点——奶油小点（1.8px / 11px 网格）外圈、赭石中点（2.8px / 13px 网格）中圈、深绿大点（3.8px / 14px 网格）内圈，各层用径向遮罩切成同心弧带，遮罩斜坡让点在带边消散。点径差就是半调的层次：不是同大小的点换颜色，而是点本身在长大缩小。

**Signature moment — the halftone arc.** Warm grey ground, deep-green headline upper-left, one arc sweeping lower-left to top-right where cream pin-dots swell into ochre dots and then into large deep-green halftone dots. It should read as a print screen at arm's length and as separate dots up close. Equal-size dots or a smooth gradient both break it.

**States & motion.** Hover: button deepens toward `--accent-text` (text flips to cream), outline button fills deep green, 180ms. Press: `translateY(1px)`. Focus-visible: 2px `--accent-2` outline, 2px offset. Dots are static. Reduced-motion collapses transitions.

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Archivo", "Inter", -apple-system, system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#BCB7B1; --card:#DFD3C3; --border:#ABA6A0; --accent:#C08948;
  --accent-text:#5E420F; --accent-2:#364838;
  --fg:#364838; --muted-fg:#48443E; --on-accent:#26221C;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:44px;line-height:1.05;letter-spacing:-.01em;margin:16px 0 8px;font-weight:700}
h2{font-size:28px;line-height:1.15;font-weight:700}
h3{font-size:20px;line-height:1.25;font-weight:600}
p{font-size:16px;line-height:1.65}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.halftone-arc{position:relative;height:240px;overflow:hidden;border-radius:10px;
  border:1px solid var(--border);background:var(--bg)}
.halftone-arc i{position:absolute;inset:0;display:block;
  -webkit-mask-repeat:no-repeat;mask-repeat:no-repeat}
.halftone-arc .h-cream{background-image:radial-gradient(circle,#DFD3C3 1.8px,transparent 1.95px);
  background-size:11px 11px;
  -webkit-mask-image:radial-gradient(125% 165% at 88% 132%,transparent 62%,#000 69%,transparent 78%);
  mask-image:radial-gradient(125% 165% at 88% 132%,transparent 62%,#000 69%,transparent 78%)}
.halftone-arc .h-ochre{background-image:radial-gradient(circle,#C08948 2.8px,transparent 2.95px);
  background-size:13px 13px;background-position:4px 3px;
  -webkit-mask-image:radial-gradient(125% 165% at 88% 132%,transparent 53%,#000 60%,transparent 69%);
  mask-image:radial-gradient(125% 165% at 88% 132%,transparent 53%,#000 60%,transparent 69%)}
.halftone-arc .h-green{background-image:radial-gradient(circle,#364838 3.8px,transparent 3.95px);
  background-size:14px 14px;background-position:7px 6px;
  -webkit-mask-image:radial-gradient(125% 165% at 88% 132%,transparent 43%,#000 51%,transparent 60%);
  mask-image:radial-gradient(125% 165% at 88% 132%,transparent 43%,#000 51%,transparent 60%)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  min-height:44px;padding:10px 22px;border-radius:10px;border:1px solid transparent;
  font:700 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:var(--on-accent);box-shadow:none;transition:background .18s,color .18s,transform .18s}
.btn:hover{background:var(--accent-text);color:#DFD3C3}
.btn:active{transform:translateY(1px)}
.btn:focus-visible{outline:2px solid var(--accent-2);outline-offset:2px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.btn-outline{background:transparent;color:var(--accent-2);border-color:var(--accent-2)}
.btn-outline:hover{background:var(--accent-2);color:#DFD3C3}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:10px;padding:24px;box-shadow:none}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 12px;font:700 12px/1.7 var(--mono);letter-spacing:.12em;text-transform:uppercase;
  background:var(--accent-2);color:#DFD3C3}
.input{min-height:44px;width:100%;border-radius:10px;border:1px solid var(--border);
  background:var(--card);padding:0 14px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 40%, transparent)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
```

- **Halftone arc:** `.halftone-arc` with three `<i>` dot layers (`.h-cream` / `.h-ochre` / `.h-green`, increasing dot size) — the signature surface (§4); dot colours palette-fixed in both themes.
- **Button:** `.btn` — ochre fill `#C08948`, warm near-black text (never white), 10px radius, 44px hit area; `.btn-outline` — deep-green border, fills green on hover.
- **Card:** `.card` — cream `#DFD3C3`, 10px radius, 1px `#ABA6A0` border, flat and dot-free.
- **Badge:** `.badge` — deep-green pill, cream mono uppercase. **Input:** `.input` — 44px, cream fill, ochre focus ring at 40%.

## 6. Dark / light handling

- Theme switch is a `.dark` class on `<html>` (default: system preference). Tokens are defined twice — `:root` for the primary theme in §2 and `.dark` (or `:root` swapped) for the adapted opposite theme. Components only ever reference the semantic `--bg` / `--card` / `--border` / `--accent` / `--fg` / `--muted-fg` variables, never a hardcoded hex.
- The adapted theme in §2 is labelled as adapted. Check contrast in both themes before shipping — if the accent fails for text-sized use on the adapted background, use the adapted `--accent-text` value from §2, never silently change the primary tokens.
- On the dark theme the deep-green dot layer darkens into the ground — acceptable (texture still reads), or lighten that layer to `#4A5A4C` in page-local CSS; do not change the palette tokens. Cream/ochre dot layers stay palette-fixed.
- Honor `prefers-reduced-motion` (collapse durations to `0.01ms`); it is in the §5/§8 CSS.

## 7. Do / Don't

**Do**
- Start from the §2 token block, never from a default palette.
- Dot size carries the tone steps — keep the three sizes distinct.
- Ochre once per view; green and grey carry everything else.
- Keep the signature detail from §4 visible in every page (it is what makes this style recognisable).
- Test both themes; hit targets ≥44×44px; focus ring on every interactive element.

**Don't**
- Don't equalise dot sizes or replace dots with a gradient.
- Don't put white text on ochre, or raw ochre small text on grey (use `--accent-text`).
- Don't stack the signature effect on every surface — one focal surface per view, the rest quiet.

### Application — exhibition page (not in the reference)

A warm-grey exhibition page: deep-green mono badge, 56px green headline, `.halftone-arc` as the middle band, cream info cards (dates, venue) in a row, one ochre button for tickets. Check: dot sizes visibly step cream→ochre→green, cards dot-free, ochre only in arc + button.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Halftone — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Archivo", "Inter", -apple-system, system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#BCB7B1; --card:#DFD3C3; --border:#ABA6A0; --accent:#C08948;
  --accent-text:#5E420F; --accent-2:#364838;
  --fg:#364838; --muted-fg:#48443E; --on-accent:#26221C;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:44px;line-height:1.05;letter-spacing:-.01em;margin:16px 0 8px;font-weight:700}
h2{font-size:28px;line-height:1.15;font-weight:700}
h3{font-size:20px;line-height:1.25;font-weight:600}
p{font-size:16px;line-height:1.65}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.halftone-arc{position:relative;height:240px;overflow:hidden;border-radius:10px;
  border:1px solid var(--border);background:var(--bg)}
.halftone-arc i{position:absolute;inset:0;display:block;
  -webkit-mask-repeat:no-repeat;mask-repeat:no-repeat}
.halftone-arc .h-cream{background-image:radial-gradient(circle,#DFD3C3 1.8px,transparent 1.95px);
  background-size:11px 11px;
  -webkit-mask-image:radial-gradient(125% 165% at 88% 132%,transparent 62%,#000 69%,transparent 78%);
  mask-image:radial-gradient(125% 165% at 88% 132%,transparent 62%,#000 69%,transparent 78%)}
.halftone-arc .h-ochre{background-image:radial-gradient(circle,#C08948 2.8px,transparent 2.95px);
  background-size:13px 13px;background-position:4px 3px;
  -webkit-mask-image:radial-gradient(125% 165% at 88% 132%,transparent 53%,#000 60%,transparent 69%);
  mask-image:radial-gradient(125% 165% at 88% 132%,transparent 53%,#000 60%,transparent 69%)}
.halftone-arc .h-green{background-image:radial-gradient(circle,#364838 3.8px,transparent 3.95px);
  background-size:14px 14px;background-position:7px 6px;
  -webkit-mask-image:radial-gradient(125% 165% at 88% 132%,transparent 43%,#000 51%,transparent 60%);
  mask-image:radial-gradient(125% 165% at 88% 132%,transparent 43%,#000 51%,transparent 60%)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  min-height:44px;padding:10px 22px;border-radius:10px;border:1px solid transparent;
  font:700 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:var(--on-accent);box-shadow:none;transition:background .18s,color .18s,transform .18s}
.btn:hover{background:var(--accent-text);color:#DFD3C3}
.btn:active{transform:translateY(1px)}
.btn:focus-visible{outline:2px solid var(--accent-2);outline-offset:2px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.btn-outline{background:transparent;color:var(--accent-2);border-color:var(--accent-2)}
.btn-outline:hover{background:var(--accent-2);color:#DFD3C3}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:10px;padding:24px;box-shadow:none}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 12px;font:700 12px/1.7 var(--mono);letter-spacing:.12em;text-transform:uppercase;
  background:var(--accent-2);color:#DFD3C3}
.input{min-height:44px;width:100%;border-radius:10px;border:1px solid var(--border);
  background:var(--card);padding:0 14px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 40%, transparent)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:760px;margin:0 auto;padding:48px 24px">
    <span class="badge">Halftone · 04</span>
    <h1>网点在长大。</h1>
    <p class="muted" style="max-width:36em">暖灰底上，奶油小点、赭石中点、深绿大点逐级长大成一道半调弧；深绿写字，赭石只标一处动作。</p>
    <div class="halftone-arc" style="margin-top:24px"><i class="h-cream"></i><i class="h-ochre"></i><i class="h-green"></i></div>
    <p style="margin-top:28px"><button class="btn">开始使用</button>
    <button class="btn btn-outline" style="margin-left:10px">查看文档</button></p>
    <div class="card" style="margin-top:14px"><p class="muted" style="margin:0;font-size:13px">Palette</p><p class="mono" style="margin:6px 0 0;font-size:13px">#BCB7B1 · #ABA6A0 · #364838 · #C08948 · #DFD3C3</p></div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
半调网点弧风：暖灰底 #BCB7B1、奶油卡 #DFD3C3、深绿 #364838 文字与骨架、赭石 #C08948 唯一暖色动作；一道弧由三层网点组成——奶油小点外圈、赭石中点、深绿大点内圈（点径递增，径向遮罩切同心带）；10px 圆角、扁平。
规则：点径差就是层次，不等大、不渐变；点只在弧面；赭石按钮用暖近黑字（不用白字），赭石小字用加深 #5E420F，次级文字加深暖灰 #48443E（#ABA6A0 只做边框）。暗色为适配版（深绿黑底、奶油字、赭石不变）。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥44×44px; honor `prefers-reduced-motion`.
6. Check the page against the reference palette: `#BCB7B1` · `#ABA6A0` · `#364838` · `#C08948` · `#DFD3C3`.
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Signature moment (§4): dot sizes step cream→ochre→green; separate dots up close, tone at distance.
9. States per §4 (flat deepen/invert, dots static); Application page keeps ochre to arc + one button.
10. No white-on-ochre and no raw-ochre small text; `#ABA6A0` used for borders only, never text.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Halftone style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
