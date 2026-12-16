# Swiss & Braun — 功能主义极简

> **元数据** — 温度：中性 · 适配媒介：信息图、时刻表式讲解、严格网格页 · 纯 HTML 还原度：≈95%（Helvetica 系统字体） · 中文排印：Helvetica 无中文，中文用黑体守网格；信号红小字用加深值保对比

> Standalone style in the [html-styles](README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference image: see `assets/10-styles/` (the style’s reference image, 1170×3780).

![Swiss & Braun — 瑞士铁路 · 博朗功能主义](assets/10-styles/10-swiss-braun.jpg)

## 1. The "Swiss & Braun" look, in a few sentences

少即更好：严格数学网格与一抹信号红，穿越半世纪不衰。档案米白底，用 1px 印刷墨黑直线严格切分网格；禁圆角、禁投影、禁装饰。Helvetica 排布信息，时刻表数字用等宽 DINish；红只标核心动作——下一班车、当前站、主按钮。

```text
Feels:  a timetable printed in 1960 and still correct; mathematical grid, ink rules, one signal red; zero noise.
Rules:
        - Paper `#F4F3EE`, panels `#EAE8E1`, rules are 1px ink `#141413` — black lines, never grey hairlines.
        - Radius is 0 on 100% of components and `box-shadow: none`; blocks touch, separated only by the ink line.
        - Helvetica display 44px/1.0/700; body 15px/1.5; timetable numbers DINish mono tabular, right-aligned in their column.
        - Signal red `#E60012` marks exactly 1 thing per view — next departure, current station, primary action; small red text uses `#C5000F`.
        - Layout is a strict 12-column grid; text column shares are fractions of the grid, never free-floating centred blocks.
        - Hover inverts ink/paper instantly; there is no transition, lift or fade — state change is a printed correction.
Swaps:  DINish → DIN Alternate / system mono; Helvetica is a system font (see §3).
Avoid:  any radius, any shadow, grey rules, a second colour, centred hero layouts, decorative icons, easing curves.
```

Use it for: timetables, schedules, information-dense posters, functionalist product pages.
Do **not** use it as-is for: playful products, rounded friendly marketing, or anything needing colour beyond the single signal red.

## 2. Color palette (exact tokens)

Primary theme — Light-first（原图主题）. These four tokens are exact:

| Token | Value | Role |
|---|---|---|
| `--bg` | `#F4F3EE` | Page background — 档案米白 |
| `--card` | `#EAE8E1` | Card surface — 博朗浅灰 |
| `--border` | `#141413` | Borders — 印刷墨黑 |
| `--accent` | `#E60012` | Accent, single focal colour — 瑞士信号红 |
| `--fg` | `#141413` | Body text |
| `--muted-fg` | `#63615B` | Secondary text |

Contrast, primary theme (WCAG): `--fg` on `--bg` 16.59:1, on `--card` 15.04:1; `--muted-fg` on `--bg` 5.57:1, on `--card` 5.05:1 — all ≥ 4.5:1 (AA for body text). `--muted-fg` was adjusted from `#6E6C66` to `#63615B` to reach AA (see ratios below).

Measured audit (extract-taste `measure.mjs image`, reference card): archive-paper cluster `#f3f2ed` 79%, panel cluster `#e0ded9` 8.9% (the `#EAE8E1` card averaged with ink rules), mid cluster `#c6c2bd` 6.2%, ink cluster `#352423` 1.8% — within JPEG tolerance of `#F4F3EE` / `#EAE8E1` / `#141413`; signal red `#E60012` is a single-mark share and does not cluster. Tokens stand unchanged.

### Adapted opposite theme (labelled — NOT from the image)

The image gives one theme only (Light-first（原图主题）). The opposite theme below is an
adaptation for pages that need both themes: same accent, neutrals swapped to the
matching light/dark ramp. Do not cite these values as the image's palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#141413` | Page background (adapted) |
| `--card` | `#1E1E1C` | Card surface (adapted) |
| `--border` | `#3A3A37` | Borders (adapted) |
| `--accent` | `#E60012` | Accent — unchanged |
| `--fg` | `#F4F3EE` | Body text (adapted) |
| `--muted-fg` | `#A8A69E` | Secondary text (adapted) |

## 3. Typography

- **Fonts: Helvetica + DINish** (`HELVETICA · STRICT GRID · SIGNAL RED · ZERO NOISE`).
- Body / headings: `"Helvetica Neue", Helvetica, Arial, sans-serif`; numbers, timestamps and labels: `"DINish", "DIN Alternate", ui-monospace, monospace`.
- Scale: Display 44px/1.0/700 (Helvetica) · Title 24px/1.15/700 · Heading 18px/1.25/700 · Body 15px/1.5/400 · Caption 12px/1.4/400 (mono, tabular)
- Big Helvetica display, timetable numbers in DINish mono. Sizes are a starter default; the strict grid and signal-red-only rule are from the reference.
- Headings slightly negative letter-spacing (`-0.02em`); small uppercase labels get positive spacing; numbers are tabular / monospace where the image shows them.
- Note: DINish is a commercial font; the starter falls back to DIN Alternate / system mono for timetable numbers. Helvetica is a system font — no webfont needed.

## 4. Signature details

数学网格：页面用 12 列网格切分，区块之间是 1px 墨黑实线（不是灰线），卡片之间没有间距概念——只有线。时刻表：左列车次（IC 8 / IR 36 / S 11）、中列目的地、右列时间，时间用 DINish 等宽、下一班标红。时钟：黑白圆表盘 + 红色秒针（SVG 直线 + 红圆点）。信号红点：8px 实心圆，只出现在当前状态处。

**Signature moment — the departure board.** A 12-column grid ruled in 1px ink on archive paper: left column service numbers (`IC 8 / IR 36 / S 11`) in mono, centre destinations in Helvetica, right column times in tabular DINish — and exactly one row marked signal red, the next departure, with an 8px red dot at the current station. Beside it the station clock: white face, black hands, red second hand with its red counterweight dot, drawn in SVG. No card gaps, no rounding, no shadow — the ink rules are the layout. If a grey line or a rounded corner appears, the board is broken.

**States & motion.** Hover: instant invert — ink fill, paper text — with `transition: none`. Press: signal-red fill, white text, instant. Focus-visible: 2px ink outline, 2px offset, square corners (inputs keep the 30%-accent ring but radius stays 0). Selected row: red time + 4px ink bar at the left edge ≈, row fill unchanged. Disabled: muted `#63615B` text, red removed, no hover invert. Motion: none beyond the clock's second hand stepping once per second; menus and dialogs appear, they do not animate. Reduced-motion changes nothing — there is nothing to reduce.

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

Derived token `--accent-text: #C5000F` (not from the reference): used for the timetable's next-departure time — 5.07–5.59:1. The raw signal red as text is 3.92–4.32:1 and fails AA.

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Helvetica Neue", Helvetica, Arial, sans-serif; --mono:"DINish", "DIN Alternate", ui-monospace, monospace;
  --bg:#F4F3EE; --card:#EAE8E1; --border:#141413; --accent:#E60012;
  --accent-text:#C5000F;
  --fg:#141413; --muted-fg:#63615B;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:44px;line-height:1.0;letter-spacing:-.01em;margin:16px 0 8px;font-weight:700}
h2{font-size:24px;line-height:1.15;letter-spacing:-.01em;font-weight:700}
h3{font-size:18px;line-height:1.25;font-weight:700}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.rule{border-top:1px solid var(--border)}
table.timetable{width:100%;border-collapse:collapse;font-size:15px}
.timetable td{padding:10px 4px;border-top:1px solid var(--border)}
.timetable .time{font-family:var(--mono);text-align:right}
.timetable .time.next{color:var(--accent-text);font-weight:700}
.swiss-grid{display:grid;grid-template-columns:160px 1fr;gap:0;border:1px solid var(--border);margin-top:0}
@media (max-width:560px){.swiss-grid{grid-template-columns:1fr}}
.signal{width:8px;height:8px;border-radius:50%;background:var(--accent);display:inline-block}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:0;border:1px solid transparent;
  font:700 14px/1 var(--sans);cursor:pointer;box-shadow:none;
  background:var(--accent);color:#fff;transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border);box-shadow:none}
.btn-outline:hover{background:var(--card)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:0;padding:20px;box-shadow:none}
.badge{display:inline-flex;align-items:center;border-radius:0;
  padding:2px 10px;font:700 12px/1.6 var(--sans);
  background:var(--accent);color:#fff}
.input{height:40px;width:100%;border-radius:0;border:1px solid var(--border);
  background:var(--card);padding:0 12px;font:400 14px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
.btn{transition:none}
.btn:hover{background:var(--fg);color:var(--bg);opacity:1}
.btn:active{background:var(--accent);color:#fff}
.btn:focus-visible{outline:2px solid var(--fg);outline-offset:2px}
.btn:disabled{color:var(--muted-fg);background:transparent;cursor:not-allowed}
.row[aria-selected="true"]{box-shadow:inset 4px 0 0 var(--fg)}
```

- **Button:** `.btn` — signal-red fill `#E60012`, white text, **radius 0**, **no shadow**; `.btn-outline` — transparent with a 1px `#141413` border, radius 0.
- **Card:** `.card` — `#EAE8E1` fill, 1px `#141413` border, **radius 0**, **no shadow**.
- **Badge:** `.badge` — signal-red fill, white text, **radius 0**.
- **Input:** `.input` — 40px, card fill, **radius 0**, 1px `#141413` border; focus ring is the accent at 30%.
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

### Application — platform dialog (not in the reference)

A 560px-max dialog as a ruled block: paper `#F4F3EE` fill, 1px ink border, radius 0, no shadow; header row split by an ink rule (Helvetica 20px/700 title left, mono platform number right); body rows on the 12-column grid with tabular times; footer rule with one red `.btn` (radius 0) and one outline button. Backdrop is flat ink at 40% ≈, no blur. Check: every corner square, every rule ink-black, red in exactly 1 place.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Swiss & Braun — Demo</title>

<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Helvetica Neue", Helvetica, Arial, sans-serif; --mono:"DINish", "DIN Alternate", ui-monospace, monospace;
  --bg:#F4F3EE; --card:#EAE8E1; --border:#141413; --accent:#E60012;
  --accent-text:#C5000F;
  --fg:#141413; --muted-fg:#63615B;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:44px;line-height:1.0;letter-spacing:-.01em;margin:16px 0 8px;font-weight:700}
h2{font-size:24px;line-height:1.15;letter-spacing:-.01em;font-weight:700}
h3{font-size:18px;line-height:1.25;font-weight:700}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.rule{border-top:1px solid var(--border)}
table.timetable{width:100%;border-collapse:collapse;font-size:15px}
.timetable td{padding:10px 4px;border-top:1px solid var(--border)}
.timetable .time{font-family:var(--mono);text-align:right}
.timetable .time.next{color:var(--accent-text);font-weight:700}
.swiss-grid{display:grid;grid-template-columns:160px 1fr;gap:0;border:1px solid var(--border);margin-top:0}
@media (max-width:560px){.swiss-grid{grid-template-columns:1fr}}
.signal{width:8px;height:8px;border-radius:50%;background:var(--accent);display:inline-block}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:0;border:1px solid transparent;
  font:700 14px/1 var(--sans);cursor:pointer;box-shadow:none;
  background:var(--accent);color:#fff;transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border);box-shadow:none}
.btn-outline:hover{background:var(--card)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:0;padding:20px;box-shadow:none}
.badge{display:inline-flex;align-items:center;border-radius:0;
  padding:2px 10px;font:700 12px/1.6 var(--sans);
  background:var(--accent);color:#fff}
.input{height:40px;width:100%;border-radius:0;border:1px solid var(--border);
  background:var(--card);padding:0 12px;font:400 14px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
.btn{transition:none}
.btn:hover{background:var(--fg);color:var(--bg);opacity:1}
.btn:active{background:var(--accent);color:#fff}
.btn:focus-visible{outline:2px solid var(--fg);outline-offset:2px}
.btn:disabled{color:var(--muted-fg);background:transparent;cursor:not-allowed}
.row[aria-selected="true"]{box-shadow:inset 4px 0 0 var(--fg)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:680px;margin:0 auto;padding:48px 24px">
    <span class="badge">Swiss &amp; Braun</span>
    <h1>Swiss &amp; Braun.</h1>
    <p class="muted">少即更好：严格数学网格与一抹信号红，穿越半世纪不衰；禁圆角、禁投影、禁装饰。</p>
    <div class="rule" style="margin-top:24px"></div>
    <div class="swiss-grid">
    <div style="padding:20px;border-right:1px solid var(--border);text-align:center"><svg viewBox="0 0 100 100" width="110" height="110"><circle cx="50" cy="50" r="46" fill="none" stroke="#141413" stroke-width="2"/><line x1="50" y1="50" x2="50" y2="22" stroke="#141413" stroke-width="3"/><line x1="50" y1="50" x2="68" y2="58" stroke="#141413" stroke-width="3"/><line x1="50" y1="50" x2="30" y2="62" stroke="#E60012" stroke-width="2"/><circle cx="50" cy="50" r="3" fill="#E60012"/></svg><p class="mono" style="margin:8px 0 0;font-size:12px;color:var(--muted-fg)">SBB · CFF</p></div>
    <div><p style="margin:0;background:var(--border);color:var(--bg);padding:10px 16px;font-weight:700">ZÜRICH HB <span class="signal" style="float:right;margin-top:6px"></span></p>
    <table class="timetable"><tr><td>IC 8</td><td>BERN</td><td class="time next">12:02</td></tr><tr><td>IR 36</td><td>BASEL</td><td class="time">12:08</td></tr><tr><td>S 11</td><td>AARAU</td><td class="time">12:14</td></tr></table></div>
    </div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
瑞士国际/博朗功能风：档案米白 #F4F3EE 底，用 1px #141413 直线严格切分网格，禁圆角投影；Helvetica 排布信息，仅用瑞士红 #E60012 标核心动作。
规则：圆角恒为 0、零投影，分隔线是 1px 墨黑不是灰线；12 列严格网格，时刻数字等宽右对齐；信号红每屏只标 1 处，小字 #C5000F；hover 瞬间反白、无过渡。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥36px; honor `prefers-reduced-motion`.
6. Check the page against the original image: [`assets/10-styles/10-swiss-braun.jpg`](assets/10-styles/10-swiss-braun.jpg).
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Radius is 0 on every component — no `*` override hack anywhere in the file.
9. Signature moment (§4): departure board on ink rules + SVG station clock with red second hand; red in exactly 1 place.
10. States per §4 (instant invert hover, red press, square focus outline, no motion); Application dialog (§7) radius 0, ink rules only.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Swiss & Braun style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
