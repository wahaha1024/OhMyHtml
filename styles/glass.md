# Glass — 暖金玻璃弧光

> **元数据** — 温度：安静 · 适配媒介：产品 hero、发布页、夜间讲解页 · 纯 HTML 还原度：≈90%（弧光为渐变近似，无真实折射） · 中文排印：中文大标题字重 600、行高 1.3，不套负字距；金色小字只用在暗底上

> Standalone style in the [OhMyHtml](../README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference palette (exact): `#F5E4D2` · `#E7C7A0` · `#C8A77E` · `#A1A38D` · `#62685A`

## 1. The "Glass" look, in a few sentences

近黑暖底上，一道暖金弧光像玻璃边缘的反光扫过画面。奶油金是唯一的亮部，鼠尾草绿只在弧光的冷侧露一点；其余全部退到暗处。界面元素是深色玻璃面：大圆角、发丝金边、极淡的内高光，文字用奶油色，像在暗室里看一件发光的器物。

```text
Feels:  a dark room, one warm arc of light on curved glass; cream-gold glow, sage shadow; quiet luxury.
Rules:
        - Near-black warm ground `#161513` (derived); the arc is the only bright area — one `.arc-hero` per view.
        - Palette exact: cream `#F5E4D2` text, gold `#E7C7A0` accent, tan `#C8A77E` muted, sage `#A1A38D` / `#62685A` cold side.
        - Cards are dark glass `#211E19` (derived), radius 24px, 1px border `#3A372F` (derived), inset top highlight, no drop shadow theatre.
        - Buttons are pills; primary is gold fill with near-black text; gold never sits on light ground as text (light theme darkens it, §2).
        - Labels are letterspaced uppercase mono; display type is light-weight and large, whitespace is darkness.
        - Hover warms the border toward gold; press is `scale(.98)`; the sweep moves, nothing bounces.
Swaps:  real glass refraction → layered radial/conic gradients + `backdrop-filter` on floating surfaces only.
Avoid:  bright backgrounds in the primary theme, blue/purple glow, neon, more than one arc, gold body text on cream, hard white cards.
```

Use it for: product heroes, launch pages, night-mode explainers, premium showcases.
Do **not** use it as-is for: dense data tools, bright documentation, or anything needing a light primary theme (use the adapted light theme only as secondary).

## 2. Color palette (exact tokens)

Primary theme — Dark-first（原图主题）. The five palette colours are exact; the near-black ground and glass neutrals are derived from the reference card's dark field and labelled as such.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#161513` | Page background — 近黑暖底（derived from the card's dark field) |
| `--card` | `#211E19` | Card surface — 深色玻璃面 (derived) |
| `--border` | `#3A372F` | Borders — 暗金发丝边 (derived) |
| `--accent` | `#E7C7A0` | Accent, single focal colour — 暖金 |
| `--accent-2` | `#A1A38D` | Cold-side secondary — 鼠尾草 |
| `--deep` | `#62685A` | Deep sage — 弧光冷侧暗部 / 图表第二色 |
| `--fg` | `#F5E4D2` | Body text — 奶油 |
| `--muted-fg` | `#C8A77E` | Secondary text — 浅驼金 |
| `--on-accent` | `#161513` | Text on accent fill (= `--bg`, derived) |

Contrast, primary theme (WCAG): `--fg` on `--bg` 14.69:1, on `--card` 13.37:1; `--muted-fg` on `--bg` 8.07:1, on `--card` 7.34:1 — all ≥ 4.5:1 (AA for body text), no adjustment needed. `--accent` as text on `--bg` is 11.36:1; `--on-accent` on `--accent` is 11.36:1. `--accent-2` on `--bg` is 7.07:1, usable for small labels.

### Adapted opposite theme (labelled — NOT from the reference)

The reference gives one theme only (dark). The light theme below is an adaptation: cream becomes the ground, sage `#62685A` becomes muted text (4.64:1 on `--bg`, 5.23:1 on `--card` — palette value, unadjusted), and the gold accent is darkened to `#7A5C36` (derived from `#C8A77E`) because raw gold fails AA on cream. Do not cite these values as the reference palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#F5E4D2` | Page background — 奶油 (palette, role swapped) |
| `--card` | `#FBF3E6` | Card surface (adapted) |
| `--border` | `#DEC7A8` | Borders (adapted) |
| `--accent` | `#7A5C36` | Accent — darkened gold (adapted; white text on it 6.16:1) |
| `--accent-2` | `#62685A` | Cold-side secondary (palette) |
| `--deep` | `#62685A` | Deep sage (palette) |
| `--fg` | `#33302A` | Body text (adapted) |
| `--muted-fg` | `#62685A` | Secondary text — palette sage, unadjusted |
| `--on-accent` | `#FFFFFF` | Text on accent fill (adapted) |

Adapted contrast: `--fg` on `--bg` 10.59:1, on `--card` 11.94:1; `--muted-fg` on `--bg` 4.64:1, on `--card` 5.23:1; `--accent` as text on `--bg` 4.96:1 — all ≥ 4.5:1.

## 3. Typography

- **Fonts: Inter light + mono labels** (`DARK GLASS · WARM ARC · CREAM GOLD`).
- Body / headings: `"Inter", -apple-system, system-ui, sans-serif`; labels, numbers: `ui-monospace, SFMono-Regular, Menlo, monospace`, uppercase, `letter-spacing:.18em`.
- Scale: Display 44px/1.1/300–600 · Title 28px/1.2/600 · Heading 20px/1.3/600 · Body 16px/1.65/400 · Caption 13px/1.5/400
- Display type is large and light; the glow does the emphasis work, not weight. Chinese display: weight 600, line-height 1.3, no negative tracking.
- Note: Inter is an open substitute; the reference card shows only a small sans label, so the stack is a starter default.

## 4. Signature details

弧光 hero：`.arc-hero` 是整页唯一的亮部——近黑底上叠三层径向渐变（右下暖金辉光、弧内鼠尾草冷晕、左上暗角），`::before` 是一道大半径圆弧的玻璃边缘：2px 奶油高光线 + 向上的金色弥散影，微微倾斜扫过画面；`::after` 是斜向玻璃扫光带。卡片是深色玻璃：24px 圆角、1px 暗金边、顶部 1px 内高光。浮层可用 `backdrop-filter: blur(18px)`，正文层不用。

**Signature moment — the arc sweep.** A near-black hero, mostly empty, with one warm gold arc entering from the lower-left, cresting as a thin cream highlight line with a soft gold bloom under it and a sage-cool falloff on its inner side, exiting top-right. Headline sits in the dark upper-left in cream; nothing else glows. If a second bright area appears, or the arc becomes a rainbow gradient, the moment is gone.

**States & motion.** Hover: card border warms toward `color-mix(in srgb, var(--accent) 45%, var(--border))`, 300ms ease; button brightens `filter:brightness(1.05)`. Press: `scale(.98)`. Focus-visible: 2px `--accent` outline, 3px offset. The sweep band may drift once on load (≤1200ms, transform only); no looping shimmer. Reduced-motion: sweep static, transitions collapse.

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Inter", -apple-system, system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#161513; --card:#211E19; --border:#3A372F; --accent:#E7C7A0;
  --accent-2:#A1A38D; --deep:#62685A;
  --fg:#F5E4D2; --muted-fg:#C8A77E; --on-accent:#161513;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:44px;line-height:1.1;letter-spacing:-.01em;margin:16px 0 8px;font-weight:600}
h2{font-size:28px;line-height:1.2;font-weight:600}
h3{font-size:20px;line-height:1.3;font-weight:600}
p{font-size:16px;line-height:1.65}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.label{font-family:var(--mono);font-size:12px;letter-spacing:.18em;text-transform:uppercase;color:var(--accent-2)}
.arc-hero{position:relative;overflow:hidden;border-radius:24px;color:#F5E4D2;
  border:1px solid var(--border);padding:40px;
  background:
    radial-gradient(120% 95% at 88% 125%, rgba(231,199,160,.55), rgba(231,199,160,0) 55%),
    radial-gradient(90% 75% at 68% 118%, rgba(161,163,141,.32), rgba(161,163,141,0) 62%),
    linear-gradient(160deg,#1D1B17,#161513 62%)}
.arc-hero::before{content:"";position:absolute;left:-25%;right:-25%;bottom:-74%;height:95%;
  border-radius:50%;border-top:2px solid rgba(245,228,210,.9);transform:rotate(-8deg);
  box-shadow:0 -20px 64px rgba(231,199,160,.45), inset 0 22px 44px rgba(255,255,255,.07);
  pointer-events:none}
.arc-hero>*{position:relative;z-index:1}
.arc-hero::after{content:"";position:absolute;inset:0;pointer-events:none;
  background:linear-gradient(115deg,transparent 42%,rgba(255,255,255,.07) 50%,transparent 58%)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  min-height:44px;padding:10px 24px;border-radius:9999px;border:1px solid transparent;
  font:600 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:var(--on-accent);box-shadow:none;transition:filter .25s,transform .25s}
.btn:hover{filter:brightness(1.05)}
.btn:active{transform:scale(.98)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border)}
.btn-outline:hover{border-color:color-mix(in srgb, var(--accent) 55%, var(--border));filter:none}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:24px;padding:24px;
  box-shadow:inset 0 1px 0 rgba(245,228,210,.08);transition:border-color .3s}
.card:hover{border-color:color-mix(in srgb, var(--accent) 45%, var(--border))}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 12px;font:500 12px/1.7 var(--mono);letter-spacing:.14em;text-transform:uppercase;
  background:transparent;color:var(--accent);border:1px solid color-mix(in srgb, var(--accent) 45%, var(--border))}
.input{min-height:44px;width:100%;border-radius:14px;border:1px solid var(--border);
  background:var(--card);padding:0 14px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
```

- **Arc hero:** `.arc-hero` — the signature surface (§4); stays dark in both themes, cream text fixed inside it.
- **Button:** `.btn` — gold fill `#E7C7A0`, near-black text, **pill**, 44px hit area; `.btn-outline` — transparent, hairline border that warms on hover.
- **Card:** `.card` — dark glass `#211E19`, 24px radius, 1px `#3A372F` border, inset top highlight, no drop shadow.
- **Badge:** `.badge` — gold mono uppercase pill outline. **Input:** `.input` — 44px, 14px radius, gold focus ring at 30%.

## 6. Dark / light handling

- Theme switch is a `.dark` class on `<html>` (default: system preference). Tokens are defined twice — `:root` for the primary theme in §2 and `.dark` (or `:root` swapped) for the adapted opposite theme. Components only ever reference the semantic `--bg` / `--card` / `--border` / `--accent` / `--fg` / `--muted-fg` variables, never a hardcoded hex.
- The adapted theme in §2 is labelled as adapted. Check contrast in both themes before shipping — if the accent fails for text-sized use on the adapted background, use the adapted `--accent-text` value from §2, never silently change the primary tokens.
- The `.arc-hero` signature surface stays near-black with cream text in the light theme too — it is a picture of the arc, not a themed surface; do not invert it.
- Honor `prefers-reduced-motion` (collapse durations to `0.01ms`); it is in the §5/§8 CSS.

- **Texture performance:** `backdrop-filter` blur stays on floating surfaces only, limited area — full-screen or stacked glass layers cause frame drops; `will-change` sparingly, only on measured jank. For floating glass surfaces (specular rim, adaptive tint, optional refraction) follow the liquid-glass material rules; this style's arc stays gradient-drawn.

## 7. Do / Don't

**Do**
- Start from the §2 token block, never from a default palette.
- Keep one arc per view; let darkness be the whitespace.
- Gold for the primary action and the arc only; sage for labels and the cold side.
- Keep the signature detail from §4 visible in every page (it is what makes this style recognisable).
- Test both themes; hit targets ≥44×44px; focus ring on every interactive element.

**Don't**
- Don't add blue/purple glow or a second bright gradient.
- Don't put raw `#E7C7A0` text on cream — the light theme's darkened accent exists for that.
- Don't stack the signature effect on every surface — one focal surface per view, the rest quiet.

### Application — launch page hero (not in the reference)

A full-width `.arc-hero` (min-height 520px): mono sage label top-left, 56px cream headline in the dark upper-left, muted tan subline, gold pill + outline pill beneath; the arc crests through the lower third and exits top-right, stats row sits below the hero on dark glass cards. Check: one bright area, headline clear of the arc's highlight line, sage appears only as label/cold falloff.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Glass — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Inter", -apple-system, system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#161513; --card:#211E19; --border:#3A372F; --accent:#E7C7A0;
  --accent-2:#A1A38D; --deep:#62685A;
  --fg:#F5E4D2; --muted-fg:#C8A77E; --on-accent:#161513;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:44px;line-height:1.1;letter-spacing:-.01em;margin:16px 0 8px;font-weight:600}
h2{font-size:28px;line-height:1.2;font-weight:600}
h3{font-size:20px;line-height:1.3;font-weight:600}
p{font-size:16px;line-height:1.65}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.label{font-family:var(--mono);font-size:12px;letter-spacing:.18em;text-transform:uppercase;color:var(--accent-2)}
.arc-hero{position:relative;overflow:hidden;border-radius:24px;color:#F5E4D2;
  border:1px solid var(--border);padding:40px;
  background:
    radial-gradient(120% 95% at 88% 125%, rgba(231,199,160,.55), rgba(231,199,160,0) 55%),
    radial-gradient(90% 75% at 68% 118%, rgba(161,163,141,.32), rgba(161,163,141,0) 62%),
    linear-gradient(160deg,#1D1B17,#161513 62%)}
.arc-hero::before{content:"";position:absolute;left:-25%;right:-25%;bottom:-74%;height:95%;
  border-radius:50%;border-top:2px solid rgba(245,228,210,.9);transform:rotate(-8deg);
  box-shadow:0 -20px 64px rgba(231,199,160,.45), inset 0 22px 44px rgba(255,255,255,.07);
  pointer-events:none}
.arc-hero>*{position:relative;z-index:1}
.arc-hero::after{content:"";position:absolute;inset:0;pointer-events:none;
  background:linear-gradient(115deg,transparent 42%,rgba(255,255,255,.07) 50%,transparent 58%)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  min-height:44px;padding:10px 24px;border-radius:9999px;border:1px solid transparent;
  font:600 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:var(--on-accent);box-shadow:none;transition:filter .25s,transform .25s}
.btn:hover{filter:brightness(1.05)}
.btn:active{transform:scale(.98)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border)}
.btn-outline:hover{border-color:color-mix(in srgb, var(--accent) 55%, var(--border));filter:none}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:24px;padding:24px;
  box-shadow:inset 0 1px 0 rgba(245,228,210,.08);transition:border-color .3s}
.card:hover{border-color:color-mix(in srgb, var(--accent) 45%, var(--border))}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 12px;font:500 12px/1.7 var(--mono);letter-spacing:.14em;text-transform:uppercase;
  background:transparent;color:var(--accent);border:1px solid color-mix(in srgb, var(--accent) 45%, var(--border))}
.input{min-height:44px;width:100%;border-radius:14px;border:1px solid var(--border);
  background:var(--card);padding:0 14px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:760px;margin:0 auto;padding:48px 24px">
    <div class="arc-hero">
      <span class="label">Glass · 01</span>
      <h1 style="max-width:12em">一道弧光，<br>扫过玻璃。</h1>
      <p style="color:#C8A77E;max-width:34em">近黑暖底，奶油金是唯一的亮部；鼠尾草只在弧光的冷侧露一点。</p>
      <p style="margin-top:28px"><button class="btn">开始使用</button>
      <button class="btn btn-outline" style="margin-left:10px">查看文档</button></p>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:14px">
      <div class="card"><p class="label" style="margin:0">Glow</p><p style="margin:6px 0;font-size:32px;font-weight:600">1 <span style="font-size:15px" class="muted">arc / view</span></p></div>
      <div class="card"><p class="label" style="margin:0">Palette</p><p class="mono" style="margin:10px 0 0;font-size:13px">#F5E4D2 · #E7C7A0 · #A1A38D</p></div>
    </div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
暖金玻璃弧光风：近黑暖底 #161513，一道暖金弧光（径向渐变辉光+2px 奶油高光弧线+斜向扫光）是唯一亮部；奶油 #F5E4D2 文字、暖金 #E7C7A0 主按钮（近黑字）、浅驼金 #C8A77E 次级文字、鼠尾草 #A1A38D/#62685A 冷侧。
规则：每屏一道弧、其余退暗；卡片深色玻璃 #211E19、24px 圆角、1px 暗金边+内高光、无投影戏剧；按钮全圆胶囊、命中区 ≥44px；标签等宽大写宽字距；hover 边框向金色变暖、按压 scale(.98)；亮色主题为适配版（奶油底、鼠尾草次级字、金色加深 #7A5C36），弧光 hero 在亮色下仍保持暗色。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥44×44px; honor `prefers-reduced-motion`.
6. Check the page against the reference palette: `#F5E4D2` · `#E7C7A0` · `#C8A77E` · `#A1A38D` · `#62685A`.
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Signature moment (§4): one arc, headline in the dark, sage only on the cold side.
9. States per §4 (border warms to gold, scale(.98) press); Application hero keeps stats below the arc.
10. Light theme uses the darkened accent `#7A5C36`; raw gold never appears as text on cream.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Glass style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
