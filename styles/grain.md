# Grain — 纸纹锈弧

> **元数据** — 温度：中性 · 适配媒介：编辑式讲解、品牌页、印刷感海报页 · 纯 HTML 还原度：≈90%（纸纹为 SVG 噪点近似） · 中文排印：衬线标题配中文宋体回退，正文行高 1.75；锈色小字用加深值保对比

> Standalone style in the [OhMyHtml](../README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference palette (exact): `#E0D3C0` · `#C17858` · `#7A7357` · `#283545` · `#152233`

## 1. The "Grain" look, in a few sentences

米纸底上压着一层细纸纹，一道锈红—橄榄—深蓝的弧带像印刷时油墨扫过纸面，边缘被颗粒咬得发毛。深蓝墨是文字，锈红只标一处动作；所有表面都带一点纸的粗糙，没有一块是光滑的塑料。

```text
Feels:  ink swept across warm paper; rust, olive and navy in one grainy arc; printed, not rendered.
Rules:
        - Paper ground `#E0D3C0` with a visible grain overlay (`.grain`, SVG feTurbulence, multiply) on hero surfaces.
        - Palette exact: rust `#C17858` accent, olive `#7A7357`, navy `#283545`, ink `#152233` text.
        - The arc band is three concentric bands — navy outer, olive middle, rust inner — edges eaten by grain, never a smooth gradient.
        - Serif display type, small radii (6px), 1px warm borders; cards are lighter paper `#EDE3D2` (derived), flat, no shadow.
        - Rust marks exactly 1 action per view; rust small text uses derived `#8A4527` (raw rust fails AA on paper).
        - Hover deepens ink/border; motion is minimal — paper does not bounce.
Swaps:  print grain → SVG feTurbulence data-URI overlay; letterpress ink → flat fills + grain.
Avoid:  glossy gradients, pure white, blue-grey UI chrome, large radii, drop shadows, grain over long body text.
```

Use it for: editorial explainers, brand pages, print-like posters, annual-report pages.
Do **not** use it as-is for: glossy product UI, dense dashboards, or anything needing crisp vector-flat surfaces.

## 2. Color palette (exact tokens)

Primary theme — Light-first（原图主题）. The five palette colours are exact; the lighter card paper, border and adjusted text colours are derived and labelled as such.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#E0D3C0` | Page background — 米纸 |
| `--card` | `#EDE3D2` | Card surface — 浅纸 (derived) |
| `--border` | `#B8A888` | Borders — 暖纸边 (derived) |
| `--accent` | `#C17858` | Accent, single focal colour — 锈红 |
| `--accent-text` | `#8A4527` | Accent as small text (derived, darkened rust) |
| `--accent-2` | `#7A7357` | Secondary — 橄榄 |
| `--ink-2` | `#283545` | Secondary ink — 深蓝灰 |
| `--fg` | `#152233` | Body text — 深蓝墨 |
| `--muted-fg` | `#5C563F` | Secondary text (derived, darkened olive) |
| `--on-accent` | `#152233` | Text on accent fill (= `--fg`) |

Contrast, primary theme (WCAG): `--fg` on `--bg` 10.89:1, on `--card` 12.62:1; `--muted-fg` on `--bg` 4.99:1, on `--card` 5.78:1 — all ≥ 4.5:1 (AA for body text). `--muted-fg` was adjusted from palette olive `#7A7357` (3.23:1 on `--bg`, fails AA) to derived `#5C563F`. Raw rust as text is 2.34:1 on `--bg`, so small rust text uses `--accent-text` `#8A4527` (4.81:1 on `--bg`, 5.58:1 on `--card`); `--on-accent` on `--accent` is 4.66:1 (white on rust would be 3.45:1 — never use it).

### Adapted opposite theme (labelled — NOT from the reference)

The reference gives one theme only (light paper). The dark theme below is an adaptation: ink navy becomes the ground, paper becomes text, rust stays the accent. Do not cite these values as the reference palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#152233` | Page background — 深蓝墨 (palette, role swapped) |
| `--card` | `#283545` | Card surface — 深蓝灰 (palette) |
| `--border` | `#3D4E63` | Borders (adapted) |
| `--accent` | `#C17858` | Accent — 锈红, unchanged |
| `--accent-text` | `#D99A78` | Accent as small text (adapted, lightened rust) |
| `--accent-2` | `#A49B7C` | Secondary — lightened olive (adapted) |
| `--ink-2` | `#E0D3C0` | Secondary ink — 米纸 (palette) |
| `--fg` | `#E0D3C0` | Body text — 米纸 (palette) |
| `--muted-fg` | `#B9AC93` | Secondary text (adapted) |
| `--on-accent` | `#152233` | Text on accent fill (= `--bg`) |

Adapted contrast: `--fg` on `--bg` 10.89:1, on `--card` 8.45:1; `--muted-fg` on `--bg` 7.17:1, on `--card` 5.57:1; `--accent-text` on `--bg` 6.76:1, on `--card` 5.25:1 — all ≥ 4.5:1.

## 3. Typography

- **Fonts: Fraunces + Inter** (`PAPER GRAIN · RUST ARC · NAVY INK`).
- Headings: `"Fraunces", Georgia, "Songti SC", serif`; body: `"Inter", -apple-system, system-ui, sans-serif`; numbers/labels: `ui-monospace, Menlo, monospace`.
- Scale: Display 44px/1.08/600 (serif) · Title 28px/1.2/600 · Heading 20px/1.3/600 · Body 16px/1.75/400 · Caption 13px/1.5/400
- Serif display against grainy paper is the editorial signal; body stays sans for long Chinese text (line-height 1.75).
- Note: Fraunces is an open substitute; the reference card shows only a small sans label, so the stack is a starter default.

## 4. Signature details

纸纹 + 锈弧：`.grain` 给表面压一层 SVG `feTurbulence` 噪点（`mix-blend-mode:multiply`，透明度克制），只用在 hero 与弧带上，长正文不压纹。`.arc-band` 是三道同心弧带——外圈深蓝 `#283545`、中圈橄榄 `#7A7357`、内圈锈红 `#C17858`——用径向渐变的硬停点切出色带，再叠纸纹把边缘咬毛；它不是平滑渐变，色带之间有明确分界。

**Signature moment — the ink arc on paper.** A warm paper hero with visible grain, serif headline in navy ink upper-left, and one arc band sweeping from lower-left to top-right: navy outside, olive, then rust inside, edges frayed by grain like a print pull. One rust button. If the bands blend into a smooth rainbow or the paper goes glossy white, it is no longer this style.

**States & motion.** Hover: border deepens to `--ink-2`, button fill darkens toward `--accent-text`, 200ms. Press: `translateY(1px)`. Focus-visible: 2px `--accent-text` outline, 2px offset. No lift, no shadow growth — paper stays flat. Reduced-motion collapses transitions.

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --serif:"Fraunces", Georgia, "Songti SC", serif;
  --sans:"Inter", -apple-system, system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#E0D3C0; --card:#EDE3D2; --border:#B8A888; --accent:#C17858;
  --accent-text:#8A4527; --accent-2:#7A7357; --ink-2:#283545;
  --fg:#152233; --muted-fg:#5C563F; --on-accent:#152233;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-family:var(--serif);font-size:44px;line-height:1.08;margin:16px 0 8px;font-weight:600}
h2{font-family:var(--serif);font-size:28px;line-height:1.2;font-weight:600}
h3{font-size:20px;line-height:1.3;font-weight:600}
p{font-size:16px;line-height:1.75}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.grain{position:relative}
.grain::after{content:"";position:absolute;inset:0;pointer-events:none;
  opacity:.65;mix-blend-mode:multiply;background-image:url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="160" height="160"><filter id="n"><feTurbulence type="fractalNoise" baseFrequency="0.9" numOctaves="2"/><feColorMatrix type="saturate" values="0"/></filter><rect width="100%" height="100%" filter="url(%23n)" opacity="0.5"/></svg>')}
.arc-band{position:relative;height:220px;overflow:hidden;border-radius:6px;
  border:1px solid var(--border);
  background:radial-gradient(125% 165% at 88% 132%,
    transparent 50%, #C17858 51%, #C17858 59%,
    #7A7357 60%, #7A7357 68%,
    #283545 69%, #283545 77%, transparent 78%)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  min-height:44px;padding:10px 22px;border-radius:6px;border:1px solid transparent;
  font:600 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:var(--on-accent);box-shadow:none;transition:background .2s,transform .2s}
.btn:hover{background:var(--accent-text);color:#F3E9D7}
.btn:active{transform:translateY(1px)}
.btn:focus-visible{outline:2px solid var(--accent-text);outline-offset:2px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--ink-2)}
.btn-outline:hover{background:var(--card);color:var(--fg)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:6px;padding:24px;box-shadow:none;
  transition:border-color .2s}
.card:hover{border-color:var(--ink-2)}
.badge{display:inline-flex;align-items:center;border-radius:6px;
  padding:2px 10px;font:600 12px/1.7 var(--mono);letter-spacing:.12em;text-transform:uppercase;
  background:transparent;color:var(--accent-text);border:1px solid var(--accent)}
.input{min-height:44px;width:100%;border-radius:6px;border:1px solid var(--border);
  background:var(--card);padding:0 14px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 35%, transparent)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
```

- **Arc band:** `.arc-band` + `.grain` — the signature surface (§4); band colours are palette-fixed in both themes.
- **Button:** `.btn` — rust fill `#C17858`, ink text `#152233` (never white), 6px radius, 44px hit area; `.btn-outline` — transparent, navy border.
- **Card:** `.card` — lighter paper `#EDE3D2`, 6px radius, 1px warm border, flat.
- **Badge:** `.badge` — mono uppercase, rust border, `--accent-text` text. **Input:** `.input` — 44px, card fill, rust focus ring at 35%.

## 6. Dark / light handling

- Theme switch is a `.dark` class on `<html>` (default: system preference). Tokens are defined twice — `:root` for the primary theme in §2 and `.dark` (or `:root` swapped) for the adapted opposite theme. Components only ever reference the semantic `--bg` / `--card` / `--border` / `--accent` / `--fg` / `--muted-fg` variables, never a hardcoded hex.
- The adapted theme in §2 is labelled as adapted. Check contrast in both themes before shipping — if the accent fails for text-sized use on the adapted background, use the adapted `--accent-text` value from §2, never silently change the primary tokens.
- Grain overlay uses `multiply` on paper; on the dark theme switch the same `.grain::after` to `mix-blend-mode:screen` at lower opacity (≈.25) or drop it — multiply on navy only muddies. The arc band colours stay palette-fixed.
- **Texture performance:** `feTurbulence` grain is confined to the `.grain::after` pseudo-element layer on hero/arc surfaces only — never a full-screen fixed overlay (repaint cost, frame drops on scroll). Keep the tile small (160px), area limited, and `will-change` off unless a measured jank proves otherwise.
- Honor `prefers-reduced-motion` (collapse durations to `0.01ms`); it is in the §5/§8 CSS.

## 7. Do / Don't

**Do**
- Start from the §2 token block, never from a default palette.
- Grain on hero/arc surfaces only; keep long text on clean paper.
- Rust once per view; olive and navy carry structure.
- Keep the signature detail from §4 visible in every page (it is what makes this style recognisable).
- Test both themes; hit targets ≥44×44px; focus ring on every interactive element.

**Don't**
- Don't smooth the arc bands into a gradient.
- Don't put white text on rust, or raw rust small text on paper (use `--accent-text`).
- Don't stack the signature effect on every surface — one focal surface per view, the rest quiet.

### Application — annual-report cover (not in the reference)

A paper cover: mono olive label, 56px serif navy headline, `.arc-band.grain` sweeping the lower half, one rust button and a navy outline button; below, three flat paper stat cards with serif numerals. Check: grain visible on the band but not under body text, band edges frayed not blurred, rust in exactly one button.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Grain — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:wght@500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --serif:"Fraunces", Georgia, "Songti SC", serif;
  --sans:"Inter", -apple-system, system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#E0D3C0; --card:#EDE3D2; --border:#B8A888; --accent:#C17858;
  --accent-text:#8A4527; --accent-2:#7A7357; --ink-2:#283545;
  --fg:#152233; --muted-fg:#5C563F; --on-accent:#152233;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-family:var(--serif);font-size:44px;line-height:1.08;margin:16px 0 8px;font-weight:600}
h2{font-family:var(--serif);font-size:28px;line-height:1.2;font-weight:600}
h3{font-size:20px;line-height:1.3;font-weight:600}
p{font-size:16px;line-height:1.75}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.grain{position:relative}
.grain::after{content:"";position:absolute;inset:0;pointer-events:none;
  opacity:.65;mix-blend-mode:multiply;background-image:url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="160" height="160"><filter id="n"><feTurbulence type="fractalNoise" baseFrequency="0.9" numOctaves="2"/><feColorMatrix type="saturate" values="0"/></filter><rect width="100%" height="100%" filter="url(%23n)" opacity="0.5"/></svg>')}
.arc-band{position:relative;height:220px;overflow:hidden;border-radius:6px;
  border:1px solid var(--border);
  background:radial-gradient(125% 165% at 88% 132%,
    transparent 50%, #C17858 51%, #C17858 59%,
    #7A7357 60%, #7A7357 68%,
    #283545 69%, #283545 77%, transparent 78%)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  min-height:44px;padding:10px 22px;border-radius:6px;border:1px solid transparent;
  font:600 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:var(--on-accent);box-shadow:none;transition:background .2s,transform .2s}
.btn:hover{background:var(--accent-text);color:#F3E9D7}
.btn:active{transform:translateY(1px)}
.btn:focus-visible{outline:2px solid var(--accent-text);outline-offset:2px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--ink-2)}
.btn-outline:hover{background:var(--card);color:var(--fg)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:6px;padding:24px;box-shadow:none;
  transition:border-color .2s}
.card:hover{border-color:var(--ink-2)}
.badge{display:inline-flex;align-items:center;border-radius:6px;
  padding:2px 10px;font:600 12px/1.7 var(--mono);letter-spacing:.12em;text-transform:uppercase;
  background:transparent;color:var(--accent-text);border:1px solid var(--accent)}
.input{min-height:44px;width:100%;border-radius:6px;border:1px solid var(--border);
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
    <span class="badge">Grain · 02</span>
    <h1>油墨扫过纸面。</h1>
    <p class="muted" style="max-width:36em">米纸底压一层细纸纹，锈红、橄榄、深蓝三道弧带边缘被颗粒咬毛；深蓝墨写字，锈红只标一处动作。</p>
    <div class="arc-band grain" style="margin-top:24px"></div>
    <p style="margin-top:28px"><button class="btn">开始使用</button>
    <button class="btn btn-outline" style="margin-left:10px">查看文档</button></p>
    <div class="card" style="margin-top:14px"><p class="muted" style="margin:0;font-size:13px">Palette</p><p class="mono" style="margin:6px 0 0;font-size:13px">#E0D3C0 · #C17858 · #7A7357 · #283545 · #152233</p></div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
纸纹锈弧风：米纸底 #E0D3C0 压 SVG feTurbulence 纸纹（multiply，只在 hero/弧带），三道同心弧带深蓝 #283545→橄榄 #7A7357→锈红 #C17858 硬分界、边缘被纸纹咬毛；深蓝墨 #152233 文字，衬线大标题，6px 小圆角、扁平无投影。
规则：锈红每屏只标一处动作，按钮锈底深蓝字（不用白字），锈色小字用加深 #8A4527；次级文字加深橄榄 #5C563F；长正文不压纸纹；hover 边框加深、无抬升。暗色为适配版（深蓝墨底、米纸字、锈红不变，纸纹改 screen 低透明）。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥44×44px; honor `prefers-reduced-motion`.
6. Check the page against the reference palette: `#E0D3C0` · `#C17858` · `#7A7357` · `#283545` · `#152233`.
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Signature moment (§4): three hard-edged bands, grain-frayed, serif headline in navy ink.
9. States per §4 (border deepens, no lift); Application cover keeps rust to one button.
10. No white-on-rust and no raw-rust small text anywhere; `--accent-text` used instead.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Grain style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
