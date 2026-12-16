# Linear — 精密暗黑派

> **元数据** — 温度：安静 · 适配媒介：开发者工具、数据密集页、issue/列表界面 · 纯 HTML 还原度：≈95% · 中文排印：中文正文 15px 行高 1.7；数字/时间戳等宽只管西文数字，中文标签别等宽

> Standalone style in the [html-styles](README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference image: see `assets/10-styles/` (the style’s reference image, 1170×3780).

![Linear — 克制暗黑 · 微光描边](assets/10-styles/01-linear.jpg)

## 1. The "Linear" look, in a few sentences

极低对比炭灰分层，容器顶边仅留一道 1px 金属微光。没有投影、没有装饰色，深度只靠 4%–6% 的亮度差和一道 8% 白描边。标题 Inter 紧字距（-0.02em），数字与时间戳一律等宽；唯一的颜色是线性靛蓝，只点在焦点上。

```text
Feels:  dense and technical; near-black ground, colour rationed to one indigo; motion you barely notice.
Rules:
        - Ink `#F4F4F5` / muted `#9A9BA0` on `#08090A`, panels `#141517`; body text is never pure `#FFFFFF`, ground never pure `#000000`.
        - Depth is 1px `rgba(255,255,255,.08)` plus a 1px top specular gradient peaking at `.35`; `box-shadow: none` on 100% of surfaces.
        - Inter 600 headings at `-0.02em`; body 15px/1.6; every number, timestamp and ID in mono tabular at 12px.
        - Accent `#5E6AD2` fills at most 1 action per view; small accent text uses derived `#9AA3E8` (raw accent fails AA as text).
        - Radius 8px controls / 12px cards; spacing on an 8px grid (card padding 20px is the one allowed off-grid value).
        - Hover is opacity `.9` or a fill change in 200ms; nothing translates more than 0px, press is `scale(.98)` ≈.
Swaps:  Geist Mono → system mono stack (see §3).
Avoid:  drop shadows, a second hue, decorative gradients, radius above 12px, coloured status blocks (dot + text only), pure-black ground.
```

Use it for: dark-first dashboards, dev tools, issue trackers, command bars — any dense product UI.
Do **not** use it as-is for: light marketing pages, playful illustrated products, or anything needing a strong brand colour (the system has one accent by design).

## 2. Color palette (exact tokens)

Primary theme — Dark-first（原图主题）. These four tokens are exact:

| Token | Value | Role |
|---|---|---|
| `--bg` | `#08090A` | Page background — 曜石暗底 |
| `--card` | `#141517` | Card surface — 炭灰浮层 |
| `--border` | `#26272B` | Borders — 微光描边 |
| `--accent` | `#5E6AD2` | Accent, single focal colour — 线性靛蓝 |
| `--fg` | `#F4F4F5` | Body text |
| `--muted-fg` | `#9A9BA0` | Secondary text |

Contrast, primary theme (WCAG): `--fg` on `--bg` 18.13:1, on `--card` 16.62:1; `--muted-fg` on `--bg` 7.18:1, on `--card` 6.59:1 — all ≥ 4.5:1 (AA for body text).

Measured audit (extract-taste `measure.mjs image`, reference card): ground cluster `#08090b` 71.2%, panel `#15171c` 13.8%, hairline `#222329` 9.1% — within JPEG cluster tolerance of the exact tokens above, so the card tokens stand unchanged; accent share is too small to cluster (rationed by design).

### Adapted opposite theme (labelled — NOT from the image)

The image gives one theme only (Dark-first（原图主题）). The opposite theme below is an
adaptation for pages that need both themes: same accent, neutrals swapped to the
matching light/dark ramp. Do not cite these values as the image's palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#F4F4F5` | Page background (adapted) |
| `--card` | `#FFFFFF` | Card surface (adapted) |
| `--border` | `#E4E4E7` | Borders (adapted) |
| `--accent` | `#5E6AD2` | Accent — unchanged |
| `--fg` | `#08090A` | Body text (adapted) |
| `--muted-fg` | `#71717A` | Secondary text (adapted) |

## 3. Typography

- **Fonts: Inter + Geist Mono** (`INTER + MONO · 1PX SPECULAR · 0 SHADOW · 8PX GRID`).
- Body / headings: `"Inter", system-ui, sans-serif`; numbers, timestamps and labels: `"Geist Mono", ui-monospace, SFMono-Regular, Menlo, monospace`.
- Scale: Display 32px/1.1/600 · Title 20px/1.3/600 · Heading 16px/1.4/600 · Body 15px/1.6/400 · Caption 12px/1.4/400
- Dense product UI: smaller body, tight display. The reference gives tracking (-0.02em) and tabular numbers, not sizes — the sizes here are a starter default.
- Headings slightly negative letter-spacing (`-0.02em`); small uppercase labels get positive spacing; numbers are tabular / monospace where the image shows them.
- Note: Geist Mono is not on Google Fonts; the starter loads Inter and falls back to the system mono stack for the mono roles. If Geist is available locally, put it first in `--mono`.

## 4. Signature details

容器用 1px `rgba(255,255,255,0.08)` 描边，顶部再叠一条从透明到 `rgba(255,255,255,0.35)` 再到透明的 1px 高光渐变（`linear-gradient(90deg, transparent, rgba(255,255,255,.35), transparent)`），模拟金属切边反光。背景是 8px 点阵（`radial-gradient(rgba(255,255,255,.04) 1px, transparent 1px)`，`background-size: 8px 8px`）。状态用小圆点 + 文字，不用彩色块。

**Signature moment — the specular issue card.** One card on the 8px dot grid whose top edge catches a 1px line of light: `linear-gradient(90deg, transparent, rgba(255,255,255,.35), transparent)` inset 8% from both corners, over a `#141517` fill with an 8%-white border and zero shadow. Inside it, a mono uppercase meta line, a 4px indigo progress bar, and a 6px indigo status dot with text. Rebuild exactly that stack — dot grid (`.04` white, 8px), card, specular line, mono meta, dot — and the page reads as this style before any logo appears. The specular line goes on the 1 focal card per view, never on every card.

**States & motion.** Hover: primary `opacity:.9`, outline fills with `--card` (200ms). Press: `scale(.98)` ≈120ms ease-out, no shadow appears. Focus-visible: 2px accent outline, 2px offset (inputs keep the 3px 30%-accent ring). Selected row: `--card` fill + 2px inset accent bar on the left edge, text stays `--fg`. Disabled: `opacity:.45`, `cursor:not-allowed`, no hover change. Motion is colour/opacity only, 120–200ms ease-out; panels do not slide or fade up. `prefers-reduced-motion` collapses all of it (§6).

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

Derived token `--accent-text: #9AA3E8` (not from the reference): used for small accent text (badge, status) — the raw accent is 3.89–4.24:1 as text and fails AA; `--accent-text` is 7.64–8.33:1.

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Inter", system-ui, sans-serif; --mono:"Geist Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#08090A; --card:#141517; --border:#26272B; --accent:#5E6AD2;
  --accent-text:#9AA3E8;
  --fg:#F4F4F5; --muted-fg:#9A9BA0;
}
body{margin:0;background-color:var(--bg);color:var(--fg);
  background-image:radial-gradient(rgba(255,255,255,.04) 1px, transparent 1px);
  background-size:8px 8px;
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:32px;line-height:1.1;letter-spacing:-.02em;margin:16px 0 8px;font-weight:600}
h2{font-size:20px;line-height:1.3;letter-spacing:-.02em;font-weight:600}
h3{font-size:16px;line-height:1.4;font-weight:600}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:8px;border:1px solid transparent;
  font:500 14px/1 var(--sans);cursor:pointer;box-shadow:none;
  background:var(--accent);color:#fff;transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border)}
.btn-outline:hover{background:var(--card)}
.card{position:relative;background:var(--card);color:var(--fg);
  border:1px solid rgba(255,255,255,.08);border-radius:12px;padding:20px;box-shadow:none}
.card.specular::before{content:"";position:absolute;top:0;left:8%;right:8%;height:1px;
  background:linear-gradient(90deg, transparent, rgba(255,255,255,.35), transparent)}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:500 12px/1.6 var(--sans);
  background:rgba(94,106,210,.14);color:var(--accent-text);border:1px solid rgba(94,106,210,.3)}
.status{display:inline-flex;align-items:center;gap:6px;padding:2px 10px;border-radius:9999px;
  background:rgba(94,106,210,.14);color:var(--accent-text);font:500 12px/1.6 var(--sans)}
.status::before{content:"";width:6px;height:6px;border-radius:50%;background:var(--accent)}
.input{height:40px;width:100%;border-radius:8px;border:1px solid rgba(255,255,255,.08);
  background:var(--card);padding:0 12px;font:400 14px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
.progress{height:4px;border-radius:9999px;background:var(--border)}
.progress i{display:block;height:100%;border-radius:inherit;background:var(--accent)}
.btn{transition:opacity .2s,transform .12s ease-out}
.btn:active{transform:scale(.98)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.btn:disabled{opacity:.45;cursor:not-allowed}
.row[aria-selected="true"]{background:var(--card);box-shadow:inset 2px 0 0 var(--accent)}
```

- **Button:** `.btn` — accent fill `#5E6AD2`, white text, 8px radius, **no shadow**; `.btn-outline` — transparent with a 1px 8%-white border.
- **Card:** `.card` — card token fill, 1px 8%-white border, 12px radius, **no shadow**; `.card.specular` adds the 1px top highlight gradient (§4).
- **Badge:** `.badge` — accent-tinted pill (14% accent fill, 30% accent border), accent text.
- **Input:** `.input` — 40px, card fill, 8px radius, 1px 8%-white border, **no shadow**; focus ring is the accent at 30%.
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

### Application — settings dialog (not in the reference)

A 560px-max dialog built only from §2/§5: `.card.specular` shell, 20px padding; title 16px/600 `-0.02em`; rows split by 1px `rgba(255,255,255,.08)` with 12px mono muted labels left and 36px controls right; one `.btn` (Save) and one `.btn-outline` (Cancel); toggles are 36×20px pills, off = `--border` fill, on = `--accent` fill with a 16px white knob. No shadow, no second hue — if the dialog needs a warning, it is a 6px dot + text, not a coloured banner. Check: specular line present once, mono labels, one indigo fill.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Linear — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Inter", system-ui, sans-serif; --mono:"Geist Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#08090A; --card:#141517; --border:#26272B; --accent:#5E6AD2;
  --accent-text:#9AA3E8;
  --fg:#F4F4F5; --muted-fg:#9A9BA0;
}
body{margin:0;background-color:var(--bg);color:var(--fg);
  background-image:radial-gradient(rgba(255,255,255,.04) 1px, transparent 1px);
  background-size:8px 8px;
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:32px;line-height:1.1;letter-spacing:-.02em;margin:16px 0 8px;font-weight:600}
h2{font-size:20px;line-height:1.3;letter-spacing:-.02em;font-weight:600}
h3{font-size:16px;line-height:1.4;font-weight:600}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:8px;border:1px solid transparent;
  font:500 14px/1 var(--sans);cursor:pointer;box-shadow:none;
  background:var(--accent);color:#fff;transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border)}
.btn-outline:hover{background:var(--card)}
.card{position:relative;background:var(--card);color:var(--fg);
  border:1px solid rgba(255,255,255,.08);border-radius:12px;padding:20px;box-shadow:none}
.card.specular::before{content:"";position:absolute;top:0;left:8%;right:8%;height:1px;
  background:linear-gradient(90deg, transparent, rgba(255,255,255,.35), transparent)}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:500 12px/1.6 var(--sans);
  background:rgba(94,106,210,.14);color:var(--accent-text);border:1px solid rgba(94,106,210,.3)}
.status{display:inline-flex;align-items:center;gap:6px;padding:2px 10px;border-radius:9999px;
  background:rgba(94,106,210,.14);color:var(--accent-text);font:500 12px/1.6 var(--sans)}
.status::before{content:"";width:6px;height:6px;border-radius:50%;background:var(--accent)}
.input{height:40px;width:100%;border-radius:8px;border:1px solid rgba(255,255,255,.08);
  background:var(--card);padding:0 12px;font:400 14px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
.progress{height:4px;border-radius:9999px;background:var(--border)}
.progress i{display:block;height:100%;border-radius:inherit;background:var(--accent)}
.btn{transition:opacity .2s,transform .12s ease-out}
.btn:active{transform:scale(.98)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.btn:disabled{opacity:.45;cursor:not-allowed}
.row[aria-selected="true"]{background:var(--card);box-shadow:inset 2px 0 0 var(--accent)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:680px;margin:0 auto;padding:48px 24px">
    <span class="badge">Linear</span>
    <h1>克制暗黑，微光描边。</h1>
    <p class="muted">极低对比炭灰分层，容器顶边仅留一道 1px 金属微光；零投影，唯一的颜色只点在焦点上。</p>
    <div class="card specular" style="margin-top:28px">
    <p style="margin:0 0 6px;font-weight:600">Refine 1px specular border tokens</p>
    <p class="muted mono" style="margin:0 0 12px;font-size:12px">LUMINOSITY · 6% WHITE <span style="float:right">72%</span></p>
    <div class="progress"><i style="width:72%"></i></div>
    <p style="margin:16px 0 0"><span class="status">In Progress</span></p>
    </div>
    <div style="display:flex;gap:12px;margin-top:16px"><button class="btn">Primary action</button><button class="btn btn-outline">Secondary</button></div>
    <input class="input" placeholder="Filter issues or run action — ⌘K" style="margin-top:16px">
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
Linear 暗黑风：底色 #08090A、卡片 #141517、零投影；容器 1px 8% 白描边 + 顶边微光渐变；Inter 紧字距配等宽数字，仅用 #5E6AD2 点亮焦点。
规则：深度只靠 1px 8% 白描边+顶边微光、零投影；靛蓝每屏只填 1 个动作，小字用 #9AA3E8；数字全等宽，hover 只变透明度、按压 scale(.98)。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥36px; honor `prefers-reduced-motion`.
6. Check the page against the original image: [`assets/10-styles/01-linear.jpg`](assets/10-styles/01-linear.jpg).
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Signature moment (§4) rebuilt at full fidelity: dot grid + specular top edge on the 1 focal card only.
9. States per §4 (hover/press/focus-visible/selected/disabled) present; Application dialog (§7) passes the same rules.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Linear style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
