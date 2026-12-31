# Dither — 抖动点阵弧

> **元数据** — 温度：大胆 · 适配媒介：海报式讲解、发布页、印刷感落地页 · 纯 HTML 还原度：≈90%（点阵为径向渐变圆点近似） · 中文排印：中文标题粗黑体守海报感；赭石小字用加深值保对比

> Standalone style in the [OhMyHtml](../README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference palette (exact): `#F6E7D2` · `#16263F` · `#B04E31` · `#CB8748` · `#2A2B2D`

## 1. The "Dither" look, in a few sentences

奶油纸上，一道弧由三色点阵抖出来：深蓝、陶土红、赭石，圆点在色带边缘逐级稀疏、消散进纸面。没有平滑渐变，只有印刷网点的颗粒。文字是近黑的粗排，界面像一张丝网印刷海报。

```text
Feels:  a screen-printed poster; navy, terracotta and ochre dissolved into dither dots on cream paper.
Rules:
        - Cream ground `#F6E7D2`; the arc is dots only — three dot layers (navy `#16263F`, terracotta `#B04E31`, ochre `#CB8748`) masked into concentric bands, fading at the edges.
        - No smooth gradients anywhere; tone changes happen by dot density, never by colour blending.
        - Ink `#2A2B2D` text, grotesk display type tight and bold, mono labels; radius 4px, flat, 1px warm borders.
        - Terracotta is the primary action (white text); navy carries structure; ochre is dot/fill only — ochre small text uses derived `#8A5718`.
        - Cards are lighter cream `#FCF3E3` (derived) and stay dot-free; dots live on the arc surface only.
        - Hover inverts or deepens flatly; motion is a hard cut or 150ms, never a soft fade of the dots.
Swaps:  print dither → `radial-gradient` dot layers + radial mask ramps.
Avoid:  smooth gradient fills, blur, glass, pastel washes, dots behind body text, a fourth hue.
```

Use it for: poster-style explainers, launch pages, print-flavoured landing pages, event pages.
Do **not** use it as-is for: calm documentation, dense data UI, or anything needing soft photographic gradients.

## 2. Color palette (exact tokens)

Primary theme — Light-first（原图主题）. The five palette colours are exact; card cream, border, muted and adjusted text colours are derived and labelled as such.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#F6E7D2` | Page background — 奶油纸 |
| `--card` | `#FCF3E3` | Card surface — 浅奶油 (derived) |
| `--border` | `#E0CDA9` | Borders — 暖纸边 (derived) |
| `--accent` | `#B04E31` | Accent, single focal colour — 陶土红 |
| `--accent-text` | `#A34428` | Accent as small text (derived, darkened terracotta) |
| `--accent-2` | `#16263F` | Secondary — 深蓝 |
| `--ochre` | `#CB8748` | Dot/fill colour — 赭石 (never small text) |
| `--ochre-text` | `#8A5718` | Ochre as small text (derived, darkened) |
| `--fg` | `#2A2B2D` | Body text — 近黑 |
| `--muted-fg` | `#6E6257` | Secondary text (derived warm grey) |
| `--on-accent` | `#FFFFFF` | Text on accent fill |

Contrast, primary theme (WCAG): `--fg` on `--bg` 11.66:1, on `--card` 12.87:1; `--muted-fg` on `--bg` 4.87:1, on `--card` 5.37:1 — all ≥ 4.5:1 (AA for body text); `--muted-fg` is derived (the palette has no muted tone) and needed no further adjustment. Raw terracotta as text is 4.34:1 on `--bg`, so small terracotta text uses `--accent-text` `#A34428` (5.06:1 on `--bg`, 5.58:1 on `--card`); white on `--accent` is 5.28:1. Raw ochre as text is 2.43:1 — ochre text always uses `--ochre-text` `#8A5718` (5.00:1 on `--bg`).

### Adapted opposite theme (labelled — NOT from the reference)

The reference gives one theme only (light cream). The dark theme below is an adaptation: navy becomes the ground, ochre becomes the accent, terracotta is lightened for text. Do not cite these values as the reference palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#16263F` | Page background — 深蓝 (palette, role swapped) |
| `--card` | `#1F3350` | Card surface (adapted) |
| `--border` | `#2E4562` | Borders (adapted) |
| `--accent` | `#CB8748` | Accent — 赭石 (palette, role swapped) |
| `--accent-text` | `#D89A5C` | Accent as small text (adapted, lightened ochre) |
| `--accent-2` | `#E08A66` | Secondary — lightened terracotta (adapted) |
| `--ochre` | `#CB8748` | Dot/fill colour — 赭石 |
| `--ochre-text` | `#D89A5C` | Ochre as small text (adapted) |
| `--fg` | `#F6E7D2` | Body text — 奶油 (palette) |
| `--muted-fg` | `#C9B99B` | Secondary text (adapted) |
| `--on-accent` | `#16263F` | Text on accent fill (= `--bg`) |

Adapted contrast: `--fg` on `--bg` 12.49:1, on `--card` 10.49:1; `--muted-fg` on `--bg` 7.88:1, on `--card` 6.61:1; `--accent-text` on `--bg` 6.29:1, on `--card` 5.28:1; `--on-accent` on `--accent` 5.13:1 — all ≥ 4.5:1.

## 3. Typography

- **Fonts: Archivo + mono labels** (`DITHER DOTS · NAVY TERRA OCHRE · CREAM`).
- Headings/body: `"Archivo", "Inter", -apple-system, system-ui, sans-serif`; labels/numbers: `ui-monospace, Menlo, monospace`, uppercase.
- Scale: Display 46px/1.02/700 tight · Title 28px/1.15/700 · Heading 20px/1.25/600 · Body 16px/1.65/400 · Caption 13px/1.5/400
- Poster grotesk: bold, tight, uppercase labels; Chinese display in heavy sans (700), line-height 1.25.
- Note: Archivo is an open substitute; the reference card shows only a small sans label, so the stack is a starter default.

## 4. Signature details

抖动点弧：`.dither-arc` 三层圆点——每层是 `radial-gradient(circle, 色 1.3px, transparent 1.4px)` 以 7px 网格平铺，再用径向遮罩切成同心弧带：外圈深蓝、中圈陶土红、内圈赭石；遮罩边缘是透明度斜坡，圆点在带边逐级消散，这就是抖动的来源。点只出现在弧面上，卡片与正文区保持干净奶油。

**Signature moment — the dither arc.** Cream poster ground, bold ink headline upper-left, and one arc sweeping lower-left to top-right made purely of dots: navy band outside dissolving into paper, terracotta, then ochre inside. Zoom in and it is all separate dots; zoom out and it reads as tone. Replace the dots with a smooth gradient and the style collapses into generic sunset art.

**States & motion.** Hover: button deepens to `--accent-text`, outline button fills navy with cream text, 150ms. Press: `translateY(1px)`. Focus-visible: 2px `--accent-2` outline, 2px offset. Dots never animate or blur. Reduced-motion collapses transitions.

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Archivo", "Inter", -apple-system, system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#F6E7D2; --card:#FCF3E3; --border:#E0CDA9; --accent:#B04E31;
  --accent-text:#A34428; --accent-2:#16263F; --ochre:#CB8748; --ochre-text:#8A5718;
  --fg:#2A2B2D; --muted-fg:#6E6257; --on-accent:#FFFFFF;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:46px;line-height:1.02;letter-spacing:-.015em;margin:16px 0 8px;font-weight:700}
h2{font-size:28px;line-height:1.15;font-weight:700}
h3{font-size:20px;line-height:1.25;font-weight:600}
p{font-size:16px;line-height:1.65}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.dither-arc{position:relative;height:240px;overflow:hidden;border-radius:4px;
  border:1px solid var(--border);background:var(--bg)}
.dither-arc i{position:absolute;inset:0;display:block;
  background-size:7px 7px;
  -webkit-mask-repeat:no-repeat;mask-repeat:no-repeat}
.dither-arc .d-navy{background-image:radial-gradient(circle,#16263F 1.3px,transparent 1.45px);
  -webkit-mask-image:radial-gradient(125% 165% at 88% 132%,transparent 63%,#000 70%,transparent 79%);
  mask-image:radial-gradient(125% 165% at 88% 132%,transparent 63%,#000 70%,transparent 79%)}
.dither-arc .d-terra{background-image:radial-gradient(circle,#B04E31 1.3px,transparent 1.45px);
  background-position:3px 2px;
  -webkit-mask-image:radial-gradient(125% 165% at 88% 132%,transparent 54%,#000 61%,transparent 70%);
  mask-image:radial-gradient(125% 165% at 88% 132%,transparent 54%,#000 61%,transparent 70%)}
.dither-arc .d-ochre{background-image:radial-gradient(circle,#CB8748 1.3px,transparent 1.45px);
  background-position:5px 4px;
  -webkit-mask-image:radial-gradient(125% 165% at 88% 132%,transparent 45%,#000 52%,transparent 61%);
  mask-image:radial-gradient(125% 165% at 88% 132%,transparent 45%,#000 52%,transparent 61%)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  min-height:44px;padding:10px 22px;border-radius:4px;border:1px solid transparent;
  font:700 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:var(--on-accent);box-shadow:none;transition:background .15s,transform .15s}
.btn:hover{background:var(--accent-text)}
.btn:active{transform:translateY(1px)}
.btn:focus-visible{outline:2px solid var(--accent-2);outline-offset:2px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.btn-outline{background:transparent;color:var(--accent-2);border-color:var(--accent-2)}
.btn-outline:hover{background:var(--accent-2);color:var(--bg)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:4px;padding:24px;box-shadow:none}
.badge{display:inline-flex;align-items:center;border-radius:4px;
  padding:2px 10px;font:700 12px/1.7 var(--mono);letter-spacing:.12em;text-transform:uppercase;
  background:var(--accent-2);color:var(--bg)}
.input{min-height:44px;width:100%;border-radius:4px;border:1px solid var(--border);
  background:var(--card);padding:0 14px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 35%, transparent)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
```

- **Dither arc:** `.dither-arc` with three `<i>` dot layers (`.d-navy` / `.d-terra` / `.d-ochre`) — the signature surface (§4); dot colours palette-fixed in both themes.
- **Button:** `.btn` — terracotta fill `#B04E31`, white text, 4px radius, 44px hit area; `.btn-outline` — navy border, fills navy on hover.
- **Card:** `.card` — light cream `#FCF3E3`, 4px radius, 1px warm border, flat and dot-free.
- **Badge:** `.badge` — navy fill, cream mono uppercase. **Input:** `.input` — 44px, card fill, terracotta focus ring at 35%.

## 6. Dark / light handling

- Theme switch is a `.dark` class on `<html>` (default: system preference). Tokens are defined twice — `:root` for the primary theme in §2 and `.dark` (or `:root` swapped) for the adapted opposite theme. Components only ever reference the semantic `--bg` / `--card` / `--border` / `--accent` / `--fg` / `--muted-fg` variables, never a hardcoded hex.
- The adapted theme in §2 is labelled as adapted. Check contrast in both themes before shipping — if the accent fails for text-sized use on the adapted background, use the adapted `--accent-text` value from §2, never silently change the primary tokens.
- On the dark theme the navy dot layer nearly merges with the navy ground — that is acceptable (the band reads by its dot texture), or lighten that layer to `#2E4562` in page-local CSS; do not change the palette tokens. Terracotta/ochre dot layers stay palette-fixed.
- Honor `prefers-reduced-motion` (collapse durations to `0.01ms`); it is in the §5/§8 CSS.

## 7. Do / Don't

**Do**
- Start from the §2 token block, never from a default palette.
- Dots only on the arc surface; keep text zones clean cream.
- Tone by dot density/mask ramps, never by blending colours.
- Keep the signature detail from §4 visible in every page (it is what makes this style recognisable).
- Test both themes; hit targets ≥44×44px; focus ring on every interactive element.

**Don't**
- Don't replace dots with a smooth gradient or blur them.
- Don't set small text in raw ochre or raw terracotta (use `--ochre-text` / `--accent-text`).
- Don't stack the signature effect on every surface — one focal surface per view, the rest quiet.

### Application — event poster page (not in the reference)

A cream poster: navy mono badge, 64px bold ink headline, `.dither-arc` sweeping the middle band full-bleed, date/venue in mono rows under a warm hairline, one terracotta button. Check: arc is visibly separate dots at 100% zoom, headline zone dot-free, ochre appears only inside the arc.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Dither — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Archivo", "Inter", -apple-system, system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#F6E7D2; --card:#FCF3E3; --border:#E0CDA9; --accent:#B04E31;
  --accent-text:#A34428; --accent-2:#16263F; --ochre:#CB8748; --ochre-text:#8A5718;
  --fg:#2A2B2D; --muted-fg:#6E6257; --on-accent:#FFFFFF;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:46px;line-height:1.02;letter-spacing:-.015em;margin:16px 0 8px;font-weight:700}
h2{font-size:28px;line-height:1.15;font-weight:700}
h3{font-size:20px;line-height:1.25;font-weight:600}
p{font-size:16px;line-height:1.65}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.dither-arc{position:relative;height:240px;overflow:hidden;border-radius:4px;
  border:1px solid var(--border);background:var(--bg)}
.dither-arc i{position:absolute;inset:0;display:block;
  background-size:7px 7px;
  -webkit-mask-repeat:no-repeat;mask-repeat:no-repeat}
.dither-arc .d-navy{background-image:radial-gradient(circle,#16263F 1.3px,transparent 1.45px);
  -webkit-mask-image:radial-gradient(125% 165% at 88% 132%,transparent 63%,#000 70%,transparent 79%);
  mask-image:radial-gradient(125% 165% at 88% 132%,transparent 63%,#000 70%,transparent 79%)}
.dither-arc .d-terra{background-image:radial-gradient(circle,#B04E31 1.3px,transparent 1.45px);
  background-position:3px 2px;
  -webkit-mask-image:radial-gradient(125% 165% at 88% 132%,transparent 54%,#000 61%,transparent 70%);
  mask-image:radial-gradient(125% 165% at 88% 132%,transparent 54%,#000 61%,transparent 70%)}
.dither-arc .d-ochre{background-image:radial-gradient(circle,#CB8748 1.3px,transparent 1.45px);
  background-position:5px 4px;
  -webkit-mask-image:radial-gradient(125% 165% at 88% 132%,transparent 45%,#000 52%,transparent 61%);
  mask-image:radial-gradient(125% 165% at 88% 132%,transparent 45%,#000 52%,transparent 61%)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  min-height:44px;padding:10px 22px;border-radius:4px;border:1px solid transparent;
  font:700 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:var(--on-accent);box-shadow:none;transition:background .15s,transform .15s}
.btn:hover{background:var(--accent-text)}
.btn:active{transform:translateY(1px)}
.btn:focus-visible{outline:2px solid var(--accent-2);outline-offset:2px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.btn-outline{background:transparent;color:var(--accent-2);border-color:var(--accent-2)}
.btn-outline:hover{background:var(--accent-2);color:var(--bg)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:4px;padding:24px;box-shadow:none}
.badge{display:inline-flex;align-items:center;border-radius:4px;
  padding:2px 10px;font:700 12px/1.7 var(--mono);letter-spacing:.12em;text-transform:uppercase;
  background:var(--accent-2);color:var(--bg)}
.input{min-height:44px;width:100%;border-radius:4px;border:1px solid var(--border);
  background:var(--card);padding:0 14px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 35%, transparent)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:760px;margin:0 auto;padding:48px 24px">
    <span class="badge">Dither · 03</span>
    <h1>色调是抖出来的。</h1>
    <p class="muted" style="max-width:36em">奶油纸上，深蓝、陶土红、赭石三层圆点抖成一道弧；没有平滑渐变，只有印刷网点的颗粒。</p>
    <div class="dither-arc" style="margin-top:24px"><i class="d-navy"></i><i class="d-terra"></i><i class="d-ochre"></i></div>
    <p style="margin-top:28px"><button class="btn">开始使用</button>
    <button class="btn btn-outline" style="margin-left:10px">查看文档</button></p>
    <div class="card" style="margin-top:14px"><p class="muted" style="margin:0;font-size:13px">Palette</p><p class="mono" style="margin:6px 0 0;font-size:13px">#F6E7D2 · #16263F · #B04E31 · #CB8748 · #2A2B2D</p></div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
抖动点阵弧风：奶油纸底 #F6E7D2，一道弧由三层圆点抖出——深蓝 #16263F 外圈、陶土红 #B04E31 中圈、赭石 #CB8748 内圈（radial-gradient 圆点 7px 网格 + 径向遮罩切同心带、带边消散）；近黑 #2A2B2D 粗排标题，4px 小圆角、扁平。
规则：全站无平滑渐变，色调只靠点密度；点只在弧面、正文区干净；陶土红主按钮白字，赭石只做点/填充、小字用加深 #8A5718，陶土小字用 #A34428；hover 硬切加深。暗色为适配版（深蓝底、赭石主色、奶油字）。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥44×44px; honor `prefers-reduced-motion`.
6. Check the page against the reference palette: `#F6E7D2` · `#16263F` · `#B04E31` · `#CB8748` · `#2A2B2D`.
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Signature moment (§4): arc is separate dots at 100% zoom, three bands, edges dissolving.
9. States per §4 (flat deepen/invert, dots never animate); Application poster keeps headline dot-free.
10. No smooth gradient anywhere; ochre/terracotta small text uses the derived text tokens.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Dither style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
