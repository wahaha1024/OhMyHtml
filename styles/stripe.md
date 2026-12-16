# Stripe — 金融精密派

> **元数据** — 温度：中性 · 适配媒介：金融/数据讲解、定价页、账单式页面 · 纯 HTML 还原度：≈90%（Söhne 换 Plus Jakarta Sans） · 中文排印：金额 tabular 右对齐；中文标题不用渐变字，网格线下中文小字对比要复查

> Standalone style in the [html-styles](README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference image: see `assets/10-styles/` (the style’s reference image, 1170×3780).

![Stripe — 网格线 · 高级渐变](assets/10-styles/03-stripe.jpg)

## 1. The "Stripe" look, in a few sentences

浅冰蓝底上叠加极淡的垂直网格线与斜切紫青渐变，像一张金融图纸。纯白悬浮卡片配柔和冷蓝阴影，主色是条纹靛紫，只用在金额曲线、主按钮和关键数字上。数字一律等宽对齐，表格感即信任感。

```text
Feels:  a financial blueprint; ice-blue paper, one indigo-violet, numbers aligned like a ledger; calm, exact, trustworthy.
Rules:
        - Ground `#F6F9FC` with 120px vertical gridlines at 4% ink; cards pure `#FFFFFF`, border `#E3E8EE`, radius 16px.
        - One shadow recipe only: `0 8px 30px rgba(10,37,64,.08)` cold-blue diffuse — never grey, never stacked twice.
        - Accent `#635BFF` only on the curve, the primary button and key figures; small accent text uses derived `#4C4BD8`.
        - Amounts are tabular/mono and right-aligned; display amount 40px/700, body 16px/1.5, ink `#0A2540` never pure black.
        - The aurora mesh is a diagonal band (115deg, accent 14% → cyan 10% → transparent) behind 1 hero area, not a page wash.
        - Hover lifts 1px and deepens the same shadow ≈200ms; press returns to 0 — no scale, no colour change.
Swaps:  Sohne → Plus Jakarta Sans (see §3).
Avoid:  grey shadows, dark ground as primary, a second saturated hue outside the mesh, left-aligned money columns, radius under 8px on cards.
```

Use it for: fintech dashboards, billing / payments pages, pricing, data-heavy SaaS.
Do **not** use it as-is for: dark-first products, playful illustration, or anything where a mesh gradient would fight the content.

## 2. Color palette (exact tokens)

Primary theme — Light-first（原图主题）. These four tokens are exact:

| Token | Value | Role |
|---|---|---|
| `--bg` | `#F6F9FC` | Page background — 冰蓝浅底 |
| `--card` | `#FFFFFF` | Card surface — 悬浮瓷白 |
| `--border` | `#E3E8EE` | Borders — 蓝灰细线 |
| `--accent` | `#635BFF` | Accent, single focal colour — 条纹靛紫 |
| `--fg` | `#0A2540` | Body text |
| `--muted-fg` | `#697386` | Secondary text |

Contrast, primary theme (WCAG): `--fg` on `--bg` 14.70:1, on `--card` 15.54:1; `--muted-fg` on `--bg` 4.52:1, on `--card` 4.78:1 — all ≥ 4.5:1 (AA for body text).

Measured audit (extract-taste `measure.mjs image`, reference card): ground cluster `#f4f8fb` 73%, border cluster `#e3e9f1` 8.3%, mesh blue `#cee7f8` 7.3%, accent cluster `#6b6cd5` 3.3% — the accent cluster is pulled toward the cyan mesh, so the exact `#635BFF` token stands; ground/border clusters are within JPEG tolerance of `#F6F9FC` / `#E3E8EE`.

### Adapted opposite theme (labelled — NOT from the image)

The image gives one theme only (Light-first（原图主题）). The opposite theme below is an
adaptation for pages that need both themes: same accent, neutrals swapped to the
matching light/dark ramp. Do not cite these values as the image's palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#0D1117` | Page background (adapted) |
| `--card` | `#161B22` | Card surface (adapted) |
| `--border` | `#2A3340` | Borders (adapted) |
| `--accent` | `#635BFF` | Accent — unchanged |
| `--fg` | `#F6F9FC` | Body text (adapted) |
| `--muted-fg` | `#8B9BAB` | Secondary text (adapted) |

## 3. Typography

- **Fonts: Sohne / Jakarta Sans** (`JAKARTA SANS · BLUEPRINT · AURORA MESH · SOFT ELEV`).
- Body / headings: `"Plus Jakarta Sans", "Sohne", "Inter", system-ui, sans-serif`; numbers, timestamps and labels: `ui-monospace, SFMono-Regular, Menlo, monospace`.
- Scale: Display 40px/1.1/700 · Title 24px/1.2/600 · Heading 18px/1.3/600 · Body 16px/1.5/400 · Caption 13px/1.4/400
- Big display size carries the large $ amount. Tabular numbers for amounts (from the reference); other sizes are a starter default.
- Headings slightly negative letter-spacing (`-0.02em`); small uppercase labels get positive spacing; numbers are tabular / monospace where the image shows them.
- Note: Sohne is a commercial font; Plus Jakarta Sans (Google Fonts) is the free stand-in used in the starter.

## 4. Signature details

背景三层叠加：垂直网格线（`repeating-linear-gradient(90deg, rgba(10,37,64,.04) 0 1px, transparent 1px 120px)`）+ 斜切渐变光带（`linear-gradient(115deg, rgba(99,91,255,.14), rgba(56,189,248,.10) 55%, transparent)`）。卡片阴影是冷蓝色弥散影：`0 8px 30px rgba(10,37,64,.08)`。金额用大号等宽数字，涨幅用绿底小标签。

**Signature moment — the balance card on the blueprint.** A white 16px-radius card floating on ice-blue graph paper (120px vertical rules, 4% ink) with the aurora band cutting diagonally behind its top corner: accent-violet at 14% into cyan at 10%, gone by 55%. Inside, one huge tabular amount, a green delta pill, and the indigo sparkline (`.spark`, 2px round-joined stroke over a 10% accent area fill) running the full card width. The cold-blue shadow `0 8px 30px rgba(10,37,64,.08)` is what makes it float — a grey shadow kills it. Mesh + grid appear once, behind the hero card; the rest of the page is plain `#F6F9FC`.

**States & motion.** Hover: card/button `translateY(-1px)` with the shadow deepening to `0 12px 36px rgba(10,37,64,.12)` ≈200ms ease-out. Press: back to `translateY(0)`, shadow to base. Focus-visible: 2px accent outline, 2px offset (inputs keep the 25%-accent ring). Selected pricing/plan card: 2px `#635BFF` border + badge, neighbours keep 1px `#E3E8EE`. Disabled: `opacity:.5`, shadow removed. Motion is lift-and-settle only; the mesh does not drift and the sparkline does not draw itself in on scroll ≈.

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

Derived token `--accent-text: #4C4BD8` (not from the reference): used for small accent text (badge) — 6.01–6.35:1. `.mesh .muted` is darkened to `#4E586E` (6.75:1) because muted text on the mesh gradient fails AA.

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Plus Jakarta Sans", "Sohne", "Inter", system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#F6F9FC; --card:#FFFFFF; --border:#E3E8EE; --accent:#635BFF;
  --accent-text:#4C4BD8;
  --fg:#0A2540; --muted-fg:#697386;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:40px;line-height:1.1;letter-spacing:-.02em;margin:16px 0 8px;font-weight:700}
h2{font-size:24px;line-height:1.2;font-weight:600}
h3{font-size:18px;line-height:1.3;font-weight:600}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.mesh{background:
  repeating-linear-gradient(90deg, rgba(10,37,64,.04) 0 1px, transparent 1px 120px),
  linear-gradient(115deg, rgba(99,91,255,.14), rgba(56,189,248,.10) 55%, transparent);
  border-radius:16px}
.mesh .muted{color:#4E586E}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:40px;padding:0 18px;border-radius:8px;border:1px solid transparent;
  font:600 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:#fff;box-shadow:0 1px 3px rgba(10,37,64,.12);transition:opacity .2s}
.btn:hover{opacity:.92}
.btn-outline{background:#fff;color:var(--fg);border-color:var(--border);box-shadow:0 1px 2px rgba(10,37,64,.06)}
.btn-outline:hover{background:var(--bg)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:16px;padding:24px;
  box-shadow:0 8px 30px rgba(10,37,64,.08)}
.num{font-family:var(--mono);font-size:36px;line-height:1.1;font-weight:700;font-variant-numeric:tabular-nums}
.up{display:inline-block;padding:2px 8px;border-radius:9999px;background:#DCFCE7;color:#15803D;
  font:600 12px/1.6 var(--sans)}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:600 12px/1.6 var(--sans);
  background:#EDEBFF;color:var(--accent-text)}
.input{height:40px;width:100%;border-radius:8px;border:1px solid var(--border);
  background:#fff;padding:0 12px;font:400 14px/1 var(--sans);color:var(--fg);
  box-shadow:0 1px 2px rgba(10,37,64,.05)}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 25%, transparent)}
@media (max-width:560px){.num{font-size:28px}}
.spark{display:block;width:100%;height:48px}
.spark polyline{fill:none;stroke:var(--accent);stroke-width:2;stroke-linejoin:round;stroke-linecap:round}
.spark .area{fill:rgba(99,91,255,.10);stroke:none}
.btn{transition:opacity .2s,transform .2s ease-out,box-shadow .2s ease-out}
.btn:hover{transform:translateY(-1px)}
.btn:active{transform:translateY(0)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.btn:disabled{opacity:.5;box-shadow:none;cursor:not-allowed}
.card[aria-selected="true"]{border:2px solid var(--accent)}
```

- **Button:** `.btn` — accent fill `#635BFF`, white text, 8px radius, one soft shadow (`0 1px 3px rgba(10,37,64,.12)`); full-width for payment actions.
- **Card:** `.card` — white fill, 16px radius, **one** cold-blue diffuse shadow `0 8px 30px rgba(10,37,64,.08)` (§4); `.mesh` is the gradient/grid background band behind it.
- **Badge:** `.badge` — accent-tinted pill (10% accent fill), accent text.
- **Input:** `.input` — 40px, white fill, 8px radius, 1px `#E3E8EE` border, faint `0 1px 2px` shadow; focus ring is the accent at 25%.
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

### Application — payout settings card (not in the reference)

A 640px-max white card, 16px radius, the one cold-blue shadow, 24px padding: title 18px/600 `#0A2540`; rows divided by 1px `#E3E8EE`, label 14px muted `#697386` left, tabular value right; bank row shows masked digits in mono; one full-width `.btn` (Save payout account); a `.spark` strip (48px high) summarises the last 30 days above the rows. No mesh inside the card — mesh stays behind hero areas. Check: money right-aligned tabular, one shadow, accent only on button + curve.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Stripe — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Plus Jakarta Sans", "Sohne", "Inter", system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#F6F9FC; --card:#FFFFFF; --border:#E3E8EE; --accent:#635BFF;
  --accent-text:#4C4BD8;
  --fg:#0A2540; --muted-fg:#697386;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:40px;line-height:1.1;letter-spacing:-.02em;margin:16px 0 8px;font-weight:700}
h2{font-size:24px;line-height:1.2;font-weight:600}
h3{font-size:18px;line-height:1.3;font-weight:600}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.mesh{background:
  repeating-linear-gradient(90deg, rgba(10,37,64,.04) 0 1px, transparent 1px 120px),
  linear-gradient(115deg, rgba(99,91,255,.14), rgba(56,189,248,.10) 55%, transparent);
  border-radius:16px}
.mesh .muted{color:#4E586E}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:40px;padding:0 18px;border-radius:8px;border:1px solid transparent;
  font:600 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:#fff;box-shadow:0 1px 3px rgba(10,37,64,.12);transition:opacity .2s}
.btn:hover{opacity:.92}
.btn-outline{background:#fff;color:var(--fg);border-color:var(--border);box-shadow:0 1px 2px rgba(10,37,64,.06)}
.btn-outline:hover{background:var(--bg)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:16px;padding:24px;
  box-shadow:0 8px 30px rgba(10,37,64,.08)}
.num{font-family:var(--mono);font-size:36px;line-height:1.1;font-weight:700;font-variant-numeric:tabular-nums}
.up{display:inline-block;padding:2px 8px;border-radius:9999px;background:#DCFCE7;color:#15803D;
  font:600 12px/1.6 var(--sans)}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:600 12px/1.6 var(--sans);
  background:#EDEBFF;color:var(--accent-text)}
.input{height:40px;width:100%;border-radius:8px;border:1px solid var(--border);
  background:#fff;padding:0 12px;font:400 14px/1 var(--sans);color:var(--fg);
  box-shadow:0 1px 2px rgba(10,37,64,.05)}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 25%, transparent)}
@media (max-width:560px){.num{font-size:28px}}
.spark{display:block;width:100%;height:48px}
.spark polyline{fill:none;stroke:var(--accent);stroke-width:2;stroke-linejoin:round;stroke-linecap:round}
.spark .area{fill:rgba(99,91,255,.10);stroke:none}
.btn{transition:opacity .2s,transform .2s ease-out,box-shadow .2s ease-out}
.btn:hover{transform:translateY(-1px)}
.btn:active{transform:translateY(0)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.btn:disabled{opacity:.5;box-shadow:none;cursor:not-allowed}
.card[aria-selected="true"]{border:2px solid var(--accent)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:680px;margin:0 auto;padding:48px 24px">
    <div class="mesh" style="border:1px solid var(--border);border-radius:16px;padding:24px">
    <span class="badge">Stripe</span>
    <h1 style="margin-top:12px">网格线，高级渐变。</h1>
    <p class="muted">浅冰蓝底 + 极淡垂直网格线与斜切紫青渐变；纯白悬浮卡片，主色只点在金额与主按钮上。</p>
    <div class="card" style="margin-top:20px">
    <p class="muted" style="margin:0 0 4px;font-size:13px">Gross Volume · USD <span class="up" style="float:right">+18.4%</span></p>
    <p class="num" style="margin:0">$48,920.00</p>
    <p style="margin:16px 0"><button class="btn" style="width:100%">Pay $49.00</button></p>
    <p class="muted" style="margin:0;font-size:13px">Pro Annual Plan ···· 4242</p>
    </div>
    </div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
Stripe 金融科技风：浅冰蓝底 #F6F9FC 叠加极淡垂直网格线与斜切紫青渐变；纯白悬浮卡片配柔和冷蓝阴影，主色 #635BFF，数字等宽对齐。
规则：阴影只有一配方冷蓝 0 8px 30px rgba(10,37,64,.08)；金额等宽右对齐，靛紫只在曲线/主按钮/关键数字，小字 #4C4BD8；mesh 只垫 1 处 hero，hover 上浮 1px。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥36px; honor `prefers-reduced-motion`.
6. Check the page against the original image: [`assets/10-styles/03-stripe.jpg`](assets/10-styles/03-stripe.jpg).
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Signature moment (§4): blueprint grid + aurora band behind the 1 hero card, `.spark` curve, cold-blue shadow (never grey).
9. States per §4 (1px lift hover, selected = 2px accent border); Application settings card (§7) keeps money tabular/right-aligned.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Stripe style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
