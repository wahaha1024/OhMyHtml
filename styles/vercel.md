# Vercel — 极致黑白派

> **元数据** — 温度：安静 · 适配媒介：开发者工具、部署/日志页、极简产品页 · 纯 HTML 还原度：≈95%（Geist 换 Inter） · 中文排印：-0.04em 只用于英文标题；中文靠字重与灰阶分层，不加色相

> Standalone style in the [html-styles](README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference image: see `assets/10-styles/` (the style’s reference image, 1170×3780).

![Vercel — 极致黑白 · 工程极简](assets/10-styles/02-vercel.jpg)

## 1. The "Vercel" look, in a few sentences

舍弃多余色相，用纯黑纯白与建筑十字线刻出锐利秩序。背景是绝对纯黑，面板只比背景亮一档，分割全靠 1px 发丝灰线；没有圆角装饰，没有阴影。主按钮反白——白底黑字，是全页最亮的一块。

```text
Feels:  architectural and absolute; pure black, hairlines, zero colour, zero decoration; stillness as confidence.
Rules:
        - Ground is pure `#000000` (72.7% of the card), panels `#0A0A0A`, hairlines `#262626`; saturation stays 0 — no tint anywhere.
        - The primary button is inverted: `#FFFFFF` fill, black text, 6px radius — it is the brightest 1 element on the page.
        - Headings Geist/Inter 700 at `-0.04em` (not the usual `-0.02em`); body 15px/1.6; logs and labels mono 12px.
        - Structure is drawn with 1px lines: 120px background grid at 5% white, `+` crosshairs at card corners, radius ≤8px.
        - Muted text is `#A1A1A1` on black; hierarchy comes from weight and grey level, never from colour or shadow.
        - Hover changes fill/opacity in 200ms; nothing moves, scales or lifts — press is an instant invert ≈.
Swaps:  Geist / Geist Mono → Inter + system mono (see §3).
Avoid:  any hue at all, drop shadows, radius above 8px, gradients, glass/blur, coloured status (grey/white text + mono label).
```

Use it for: deployment dashboards, dev-tool landing pages, docs, minimal engineering products.
Do **not** use it as-is for: colourful brand marketing, warm editorial pages, or anything needing more than black/white/grey.

## 2. Color palette (exact tokens)

Primary theme — Dark-first（原图主题）. These four tokens are exact:

| Token | Value | Role |
|---|---|---|
| `--bg` | `#000000` | Page background — 绝对纯黑 |
| `--card` | `#0A0A0A` | Card surface — 深墨面板 |
| `--border` | `#262626` | Borders — 发丝灰线 |
| `--accent` | `#FFFFFF` | Accent, single focal colour — 锐白主钮 |
| `--fg` | `#FAFAFA` | Body text |
| `--muted-fg` | `#A1A1A1` | Secondary text |

Contrast, primary theme (WCAG): `--fg` on `--bg` 20.12:1, on `--card` 18.97:1; `--muted-fg` on `--bg` 8.13:1, on `--card` 7.66:1 — all ≥ 4.5:1 (AA for body text).

Measured audit (extract-taste `measure.mjs image`, reference card): ground `#000000` 72.7% (exact), panel cluster `#0d0d0d` 18.2%, hairline cluster `#2a2a2a` 5.5% — cluster averages sit ~1 step above the exact `#0A0A0A` / `#262626` tokens (JPEG + antialiased text), so the card tokens stand unchanged. Saturation is 0 in every cluster: the card is truly colourless.

### Adapted opposite theme (labelled — NOT from the image)

The image gives one theme only (Dark-first（原图主题）). The opposite theme below is an
adaptation for pages that need both themes: same accent, neutrals swapped to the
matching light/dark ramp. Do not cite these values as the image's palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#FFFFFF` | Page background (adapted) |
| `--card` | `#FAFAFA` | Card surface (adapted) |
| `--border` | `#E5E5E5` | Borders (adapted) |
| `--accent` | `#FFFFFF` | Accent — unchanged |
| `--fg` | `#000000` | Body text (adapted) |
| `--muted-fg` | `#737373` | Secondary text (adapted) |

## 3. Typography

- **Fonts: Geist + Geist Mono** (`GEIST SANS · PURE #000 · 1PX HAIRLINE · CROSSHAIR`).
- Body / headings: `"Geist", "Inter", system-ui, sans-serif`; numbers, timestamps and labels: `"Geist Mono", ui-monospace, SFMono-Regular, Menlo, monospace`.
- Scale: Display 40px/1.05/700 · Title 22px/1.25/600 · Heading 16px/1.4/600 · Body 15px/1.6/400 · Caption 12px/1.4/400 (mono)
- Tracking -0.04em on headings (from the reference); sizes are a starter default, not from the reference.
- Headings at `-0.04em` (tighter than the usual `-0.02em`); small uppercase labels get positive spacing; numbers are tabular / monospace where the image shows them.
- Note: Geist / Geist Mono are not on Google Fonts; the starter loads Inter and falls back to the system sans/mono stacks. If Geist is available locally, put it first.

## 4. Signature details

建筑网格：背景用 `linear-gradient` 画出极淡的垂直/水平线（`rgba(255,255,255,.05)`，间距 120px）。四角十字准星：卡片四个角各放一个 `+` 标记（伪元素或绝对定位的 16px 十字线，`color: var(--muted-fg)`），这是 Vercel 部署面板的标志。日志用等宽字体、灰色时间戳 + 白色正文。

**Signature moment — the crosshair deployment panel.** A `#0A0A0A` panel on pure black, ruled by 1px `#262626` hairlines, with a 16px `+` crosshair centred on each of its 4 corners (muted grey, 1px strokes), over a background grid of 5%-white lines every 120px. Inside: a mono log — grey timestamps, white message text — and one inverted white button. Rebuild the corner marks and the grid first; they are the recognisable part, the panel fill is not. Crosshairs belong to the 1 hero panel per view, not to every card.

**States & motion.** Hover: primary `opacity:.85` ≈, outline fills `#0A0A0A`. Press: instant invert (white↔black) with no transition ≈ — mechanical, not springy. Focus-visible: 2px white outline, 2px offset (inputs keep the 25%-white ring). Selected nav/tab: white text + 1px white underline, others `#A1A1A1`. Disabled: text drops to `#A1A1A1` at `opacity:.5`, fill removed. Motion: essentially none beyond 200ms fill changes — no slide, scale, fade-up or parallax; a deployment log appends lines, it does not animate them in.

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Geist", "Inter", system-ui, sans-serif; --mono:"Geist Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#000000; --card:#0A0A0A; --border:#262626; --accent:#FFFFFF;
  --fg:#FAFAFA; --muted-fg:#A1A1A1;
}
body{margin:0;background-color:var(--bg);color:var(--fg);
  background-image:linear-gradient(rgba(255,255,255,.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,.05) 1px, transparent 1px);
  background-size:120px 120px;
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:40px;line-height:1.05;letter-spacing:-.04em;margin:16px 0 8px;font-weight:700}
h2{font-size:22px;line-height:1.25;letter-spacing:-.04em;font-weight:600}
h3{font-size:16px;line-height:1.4;font-weight:600}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:6px;border:1px solid transparent;
  font:500 14px/1 var(--sans);cursor:pointer;box-shadow:none;
  background:#FFFFFF;color:#000000;transition:opacity .2s}
.btn:hover{opacity:.85}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border)}
.btn-outline:hover{background:var(--card)}
.card{position:relative;background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:8px;padding:20px;box-shadow:none}
.card.crosshair .ch{position:absolute;width:14px;height:14px;pointer-events:none}
.card.crosshair .ch::before{content:"";position:absolute;left:6px;top:0;width:1px;height:14px;background:var(--muted-fg)}
.card.crosshair .ch::after{content:"";position:absolute;top:6px;left:0;width:14px;height:1px;background:var(--muted-fg)}
.card.crosshair .ch.tl{top:-7px;left:-7px}.card.crosshair .ch.tr{top:-7px;right:-7px}
.card.crosshair .ch.bl{bottom:-7px;left:-7px}.card.crosshair .ch.br{bottom:-7px;right:-7px}
.badge{display:inline-flex;align-items:center;border-radius:4px;
  padding:2px 8px;font:500 11px/1.6 var(--mono);letter-spacing:.08em;text-transform:uppercase;
  background:transparent;color:var(--muted-fg);border:1px solid var(--border)}
.log{font-family:var(--mono);font-size:13px;line-height:1.7;color:var(--muted-fg)}
.log b{color:var(--fg);font-weight:600}
.input{height:40px;width:100%;border-radius:6px;border:1px solid var(--border);
  background:var(--card);padding:0 12px;font:400 14px/1 var(--mono);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px rgba(255,255,255,.25)}
.btn:active{background:var(--fg);color:var(--bg);opacity:1}
.btn:focus-visible{outline:2px solid var(--fg);outline-offset:2px}
.btn:disabled{opacity:.5;cursor:not-allowed}
.tab[aria-selected="true"]{color:var(--fg);box-shadow:inset 0 -1px 0 var(--fg)}
```

- **Button:** `.btn` — **white fill, black text** (the inverted primary), 6px radius, **no shadow**; `.btn-outline` — transparent with a 1px `#262626` hairline.
- **Card:** `.card` — `#0A0A0A` fill, 1px `#262626` hairline, 8px radius, **no shadow**; `.card.crosshair` adds the four `+` corner marks (§4).
- **Badge:** `.badge` — mono uppercase tag, transparent fill, 1px hairline, 4px radius.
- **Input:** `.input` — 40px, card fill, 6px radius, mono text; focus ring is white at 25%.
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

### Application — empty state (not in the reference)

A 640px-max empty panel: `#0A0A0A` fill, 1px `#262626` border, 8px radius, `+` crosshairs on the 4 corners, 48px padding; mono uppercase caption 12px `#A1A1A1` (`NO DEPLOYMENTS`), heading 22px/600 `-0.04em`, one inverted white `.btn`, one outline `.btn`. No illustration, no icon in a coloured circle — the emptiness is the graphic. Check: saturation still 0, crosshairs present, exactly 1 white fill.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Vercel — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Geist", "Inter", system-ui, sans-serif; --mono:"Geist Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#000000; --card:#0A0A0A; --border:#262626; --accent:#FFFFFF;
  --fg:#FAFAFA; --muted-fg:#A1A1A1;
}
body{margin:0;background-color:var(--bg);color:var(--fg);
  background-image:linear-gradient(rgba(255,255,255,.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,.05) 1px, transparent 1px);
  background-size:120px 120px;
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:40px;line-height:1.05;letter-spacing:-.04em;margin:16px 0 8px;font-weight:700}
h2{font-size:22px;line-height:1.25;letter-spacing:-.04em;font-weight:600}
h3{font-size:16px;line-height:1.4;font-weight:600}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:6px;border:1px solid transparent;
  font:500 14px/1 var(--sans);cursor:pointer;box-shadow:none;
  background:#FFFFFF;color:#000000;transition:opacity .2s}
.btn:hover{opacity:.85}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border)}
.btn-outline:hover{background:var(--card)}
.card{position:relative;background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:8px;padding:20px;box-shadow:none}
.card.crosshair .ch{position:absolute;width:14px;height:14px;pointer-events:none}
.card.crosshair .ch::before{content:"";position:absolute;left:6px;top:0;width:1px;height:14px;background:var(--muted-fg)}
.card.crosshair .ch::after{content:"";position:absolute;top:6px;left:0;width:14px;height:1px;background:var(--muted-fg)}
.card.crosshair .ch.tl{top:-7px;left:-7px}.card.crosshair .ch.tr{top:-7px;right:-7px}
.card.crosshair .ch.bl{bottom:-7px;left:-7px}.card.crosshair .ch.br{bottom:-7px;right:-7px}
.badge{display:inline-flex;align-items:center;border-radius:4px;
  padding:2px 8px;font:500 11px/1.6 var(--mono);letter-spacing:.08em;text-transform:uppercase;
  background:transparent;color:var(--muted-fg);border:1px solid var(--border)}
.log{font-family:var(--mono);font-size:13px;line-height:1.7;color:var(--muted-fg)}
.log b{color:var(--fg);font-weight:600}
.input{height:40px;width:100%;border-radius:6px;border:1px solid var(--border);
  background:var(--card);padding:0 12px;font:400 14px/1 var(--mono);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px rgba(255,255,255,.25)}
.btn:active{background:var(--fg);color:var(--bg);opacity:1}
.btn:focus-visible{outline:2px solid var(--fg);outline-offset:2px}
.btn:disabled{opacity:.5;cursor:not-allowed}
.tab[aria-selected="true"]{color:var(--fg);box-shadow:inset 0 -1px 0 var(--fg)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:680px;margin:0 auto;padding:48px 24px">
    <span class="badge">Vercel</span>
    <h1>极致黑白，工程极简。</h1>
    <p class="muted">舍弃多余色相，用纯黑纯白与建筑十字线刻出锐利秩序；主按钮反白，是全页最亮的一块。</p>
    <div class="card crosshair gridbg" style="margin-top:28px"><i class="ch tl"></i><i class="ch tr"></i><i class="ch bl"></i><i class="ch br"></i>
    <p class="mono" style="margin:0 0 4px;font-size:13px">▲ prod-edge.vercel.app <span style="float:right;color:var(--muted-fg)">● Ready</span></p>
    <p class="log" style="margin:12px 0">14:02:11 Cloning github.com/acme/web<br>14:02:14 Compiled Edge Middleware <b>42kB</b><br>14:02:18 <b>✓ Deployment ready</b> on Global Edge</p>
    <div style="display:flex;gap:12px"><button class="btn">Visit Production →</button><button class="btn btn-outline">Inspect Logs</button></div>
    </div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
Vercel 黑白极简风：纯黑 #000000 背景、#0A0A0A 面板配 1px #262626 建筑网格与四角 + 十字准星；Geist 字体，主按钮反白 #FFFFFF。
规则：饱和度恒为 0，主按钮反白且是全页最亮 1 处；标题 -0.04em，120px 网格+四角 + 准星只给主面板；动效近乎为零，按压瞬间反白。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥36px; honor `prefers-reduced-motion`.
6. Check the page against the original image: [`assets/10-styles/02-vercel.jpg`](assets/10-styles/02-vercel.jpg).
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Signature moment (§4): 120px grid + 4 corner crosshairs on the 1 hero panel; saturation 0 everywhere.
9. States per §4 (instant-invert press, white focus outline, selected underline); Application empty state (§7) stays colourless.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Vercel style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
