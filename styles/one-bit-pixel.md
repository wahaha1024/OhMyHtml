# One-Bit Pixel — 1-bit 黑白像素

> **元数据** — 温度：大胆 · 适配媒介：个人主页、索引、书单/时间线、打印感页面 · 纯 HTML 还原度：≈90%（像素字体为开源替代） · 中文排印：像素字体无中文，中文用等宽或宋体并靠抖动分层；反色 hover 中文同样适用

> Standalone style in the [html-styles](README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Source: [`xinrui-z/xinrui-z.github.io`](https://github.com/xinrui-z/xinrui-z.github.io) (MIT, studied 2026-12-11). The upstream README invites reuse as a starting point and asks for credit with a link back — credit line: `Design based on xinrui-z.github.io by Xinrui Zhou (https://github.com/xinrui-z/xinrui-z.github.io)`.

Reference screenshots (the real site, light and dark):

![One-Bit Pixel — home, light](assets/one-bit-pixel/home-light.png)

![One-Bit Pixel — home, dark](assets/one-bit-pixel/home-dark.png)

## 1. The "One-Bit Pixel" look, in a few sentences

1-bit: black ink on white paper (light), white ink on black paper (dark). **No grays for fills** — tone comes from dither patterns, like an old monochrome screen. Geometry is absolute: radius 0 everywhere, 2px solid ink borders, hard offset shadows (6px 6px 0 ink), 2px rules above the masthead and footer. Type is split into four pixel/mono roles and everything steps, never glides: blinking cursors, flipping tally digits, typewriter log lines. Interaction has exactly one move — **invert**: hover a link, a row, a button and ink becomes paper and paper becomes ink. There is no accent colour, no gradient, no blur.

Use it for: personal homepages and indexes, bookshelves, recipe lists, timelines, visitor counters — any page that wants to read like a printed monochrome index.
Do **not** use it as-is for: brand-heavy colourful marketing, photo-led pages, dashboards that need colour to encode meaning (here colour does not exist — use dither density and inversion instead), or anything that needs rounded, soft, glassy surfaces.

```
Feels:  printed monochrome index; paper first, ink second; tone is pattern, never colour
Rules:  - Paper is ≈88% of pixels, saturation 0; ink #111 on #fff / #f0f0f0 on #0e0e0e
        - No gray fills: tone = dither pat-0..5 at 4px/8px; --faint never carries text
        - Radius 0 everywhere; borders 2px ink; hard shadow 6px 6px 0 (4px ≤520px)
        - Four font roles, never one: Silkscreen labels 11-13px, Pixelify 500 display,
          IBM Plex Mono 15/1.7 body, Jersey 15 tally only (Silkscreen 5 reads as S)
        - Hover/current/focus invert ink<->paper instantly, 0ms; no accent colour exists
        - Motion steps, never eases: blink 1.1s steps(1), flip .6s, type .7s steps(16)
Swaps:  none — all four faces are open licence (source self-hosts woff2 subsets)
Avoid:  any hue, gray fills, border-radius, blur/glass, smooth easing, emoji markers
```

### How it differs from Nothing

Nothing ([nothing.md](nothing.md)) is also pixel + dot-matrix, but it is a *hardware* look: black ground, white type, and one signal red (`#D71921`) doing all the emphasis, with 20px capsule modules. One-Bit Pixel is *print*: zero colour at all, light paper as the default, dither patterns instead of gray fills, four font roles instead of one pixel face, and invert-on-hover instead of a red accent. Use One-Bit Pixel when you want pure monochrome / print-like; use Nothing when you want the red signal + dot-grid hardware feel.

## 2. Color palette (exact tokens)

Light (`:root`) — the primary theme, black ink on white paper:

| Token | Value | Role |
|---|---|---|
| `--paper` | `#ffffff` | Page background — white paper |
| `--ink` | `#111111` | Body text, borders, fills — black ink |
| `--ink-soft` | `#3a3a3a` | Secondary text (intro, lede) |
| `--muted` | `#666666` | Labels, captions, secondary text |
| `--faint` | `#c8c8c8` | Decorative only — dotted grid lines, focus halo. **Never text** (1.67:1) |

Dark (`:root[data-theme="dark"]`, and `prefers-color-scheme: dark` when no explicit theme) — white ink on black paper:

| Token | Value | Role |
|---|---|---|
| `--paper` | `#0e0e0e` | Page background — black paper |
| `--ink` | `#f0f0f0` | Body text, borders, fills — white ink |
| `--ink-soft` | `#cccccc` | Secondary text |
| `--muted` | `#9b9b9b` | Labels, captions, secondary text |
| `--faint` | `#3c3c3c` | Decorative only — dotted grid lines, focus halo. **Never text** (1.75:1) |

Contrast, WCAG (computed): light `--ink`/`--paper` 18.88:1, `--ink-soft` 11.37:1, `--muted` 5.74:1; dark `--ink`/`--paper` 16.94:1, `--ink-soft` 12.02:1, `--muted` 6.95:1 — all ≥ 4.5:1 (AA for body text). `--faint` is 1.67:1 (light) / 1.75:1 (dark): it is a pattern/border token, never a text colour, and the starter uses it only for the timeline dotted grid and the input focus halo.

There is no adapted opposite theme to invent here: the source ships both themes already, so the two tables above **are** the palette. Re-measured 2026-12-14 with extract-taste (`measure.mjs site` on a local mirror of the live site + `image` on both screenshots): root variables match both tables exactly, no `≈` values. Screenshot palette shares: paper 87.9% (light) / 88% (dark), saturation 0 in every band — the grays a palette tool reports (`#c9c9c9`, `#404040`) are anti-aliasing and dither averaging, not fills.

## 3. Typography

Four roles, each with its own font — do not collapse them into one:

- **Pixel labels — `--pixel: "Silkscreen"`** (Google Fonts): wordmark 17px, nav 12px, eyebrows 12px, black header bars 11–12px, fact `dt` 11px, index cursor 14px. Always uppercase, letter-spacing `.04–.06em`.
- **Display — `--display: "Pixelify Sans"`** (Google Fonts, weight 500): headings — hero `h1` 54px/1.06, page `h1` 48px/1.05, `h2` 26px, index names 24px, lens titles 20px. Letter-spacing 0.
- **Body — `--mono: "IBM Plex Mono"`** (Google Fonts, 400/500): body 15px/1.7, prose 16px/1.8, facts `dd` 13.5px/1.6, legend 12px. This is the reading font — never set body copy in a pixel font.
- **Tally — `--tally: "Jersey 15"`** (Google Fonts): visitors numbers only — 68px total, 29px facts, 24px lens title. The source comment says it plainly: *"pixel, but 5 never reads as S"* — Jersey 15 was chosen because Silkscreen's `5` reads as `S`, so never use Silkscreen for the tally numbers.

Scale (from the source): Display 54px/1.06/500 (hero) · Page H1 48px/1.05/500 · H2 26px/1.2/500 · Index name 24px/1.2/500 · Body 15px/1.7/400 · Caption 12px/1.6/400. Pixel labels are 11–13px uppercase; numbers are tabular (`font-variant-numeric: tabular-nums` on the tally).

## 4. Signature details

**Dither patterns — the whole tonal system.** Copy these exactly (from the source); they replace every gray fill. `pat-0` solid ink; `pat-1` 4px checker; `pat-2` horizontal 2px lines; `pat-3` 8px diagonal dots (4 layered conic-gradients); `pat-4` 4px dots; `pat-5` vertical 2px lines:

```css
.pat-0{background:var(--ink)}
.pat-1{background:repeating-conic-gradient(var(--ink) 0 25%,var(--paper) 0 50%) 0 0/4px 4px}
.pat-2{background:repeating-linear-gradient(to bottom,var(--ink) 0 2px,var(--paper) 2px 4px)}
.pat-3{background:conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 0 0/8px 8px,conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 2px 2px/8px 8px,conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 4px 4px/8px 8px,conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 6px 6px/8px 8px,var(--paper)}
.pat-4{background:conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 0 0/4px 4px,var(--paper)}
.pat-5{background:repeating-linear-gradient(to right,var(--ink) 0 2px,var(--paper) 2px 4px)}
```

**Geometry:** radius 0 everywhere — the source has no `border-radius` at all. Borders are 2px solid ink (1px only for dashed separators and table rules). Hard offset shadow `6px 6px 0 var(--ink)` on figure windows / avatar / visitors figure (4px on ≤520px). Masthead and footer use a 2px rule. Page: `max-width: 1040px`, padding `28px 32px`; prose column `656px`.

**Invert, never a new colour:** `a:hover { background: var(--ink); color: var(--paper) }`, nav `a[aria-current]` inverted, index rows invert on hover/focus and a blinking `>` cursor appears, buttons invert on hover, `::selection` ink/paper, `:focus-visible` 2px solid ink, offset 3px.

**Signature moment — the figure window.** The thing people remember is a bordered "instrument" on plain paper: 2px ink frame, `6px 6px 0` hard shadow, a head row (13px Silkscreen label + striped `.figure-rule` + range + 26px `↻` replay square), dither bars inside over a dotted `--faint` grid, then a `.lens` strip whose kicker flips to a black bar when a chapter is picked. Rebuild it at that fidelity — head, rule, bars, legend keys, lens — and the page reads as this style even before the hero. The live version is JS (SVG timeline, stepped reveal, lens sheet ≤900px); the starter's static bars + legend + lens are the honest stand-in. Second signature: the avatar card — black head bar over an always-white 128×128 pixel screen, lit in both themes.

**Stepped motion, never smooth** (verified against the live CSS 2026-12-14):

| Animation | Value | Used for |
|---|---|---|
| `blink` | `1.1s steps(1) infinite` | index `>` cursor, status dot, now-cursor |
| `flip` | `.6s steps(1)` | tally digit change (inverts in 3 beats) |
| `type` | `.7s steps(16)` | fresh log line (clip-path wipe) |
| timeline reveal | `opacity .45s steps(3)` | chapter reveal, one beat per chapter |
| lens sheet | `transform .2s steps(4)` | lens becoming a bottom sheet (≤900px) |
| timeline dim | `opacity .15s steps(2)` | non-hovered chapters fade while one is picked |
| hover invert | `0ms` — no transition | links, rows, buttons, nav flip ink/paper instantly |
| `blink` (zed) | `1.6s steps(1) infinite` | timeline "me" marker, slower than the cursor |
| `flip` (log time) | `.9s steps(1)` | fresh visitor-log timestamp |

`prefers-reduced-motion` kills all animation and transition (`animation: none !important; transition: none !important`).

**Other signature marks:** eyebrow = 12px Silkscreen uppercase + 6px square bullet; black header bars (`.now-head`, `.kitchen-group h3`, `.vis-panel h2`) with 11–12px pixel labels; figure-rule = striped `repeating-linear-gradient` bar; timeline dotted grid (`stroke-dasharray: 2 4` in the SVG, dotted background in the static stand-in); dashed 1px separators between facts/log rows.

### Optional JS (not part of this style — describe, don't fake)

Three parts of the real site are JS and have no CSS equivalent; the starter works without them and uses static stand-ins instead:

- **Timeline SVG** (`script.js`): stepped reveal, clickable chapters, lens panel that becomes a bottom sheet on ≤900px. Stand-in: static dither bars (`.pat-1/.pat-2/.pat-5`) + legend + lens.
- **Pixel sky** (`weather.js`): canvas rain/snow/stars behind the hero, dithering away at the bottom, fed by Open-Meteo. Stand-in: none — the hero works on plain paper.
- **Visitors globe** (`globe.js`): dot-matrix canvas globe, draggable. Stand-in: a static dot-grid panel (`.globe-standin`) + the Jersey 15 tally.

## 5. Core components (concrete CSS)

Base layer (shared by every component in this file). The CSS below is the style — the starter in §8 uses this exact block:

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  color-scheme:light;
  --paper:#ffffff; --ink:#111111; --ink-soft:#3a3a3a; --muted:#666666; --faint:#c8c8c8;
  --pixel:"Silkscreen","Courier New",monospace;
  --display:"Pixelify Sans","Silkscreen",ui-monospace,monospace;
  --mono:"IBM Plex Mono",ui-monospace,Menlo,Consolas,monospace;
  --tally:"Jersey 15","Silkscreen",ui-monospace,monospace;
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    color-scheme:dark;
    --paper:#0e0e0e; --ink:#f0f0f0; --ink-soft:#cccccc; --muted:#9b9b9b; --faint:#3c3c3c;
  }
}
:root[data-theme="dark"]{
  color-scheme:dark;
  --paper:#0e0e0e; --ink:#f0f0f0; --ink-soft:#cccccc; --muted:#9b9b9b; --faint:#3c3c3c;
}
body{margin:0;background:var(--paper);color:var(--ink);
  font:400 15px/1.7 var(--mono);-webkit-font-smoothing:antialiased}
main{max-width:1040px;margin:0 auto;padding:28px 32px 40px}
h1,h2,h3{margin:0;font-family:var(--display);font-weight:500;letter-spacing:0}
h1{font-size:54px;line-height:1.06}
h2{font-size:26px;line-height:1.2}
p{margin:0}
a{color:var(--ink);text-decoration-thickness:2px;text-underline-offset:4px}
a:hover{background:var(--ink);color:var(--paper);text-decoration:none}
::selection{background:var(--ink);color:var(--paper)}
:focus-visible{outline:2px solid var(--ink);outline-offset:3px}
.muted{color:var(--muted)}
.mono{font:400 12px/1.6 var(--mono);color:var(--muted)}
.eyebrow{font:400 12px/1.6 var(--pixel);text-transform:uppercase;letter-spacing:.06em;color:var(--muted)}
.eyebrow::before{content:"";display:inline-block;width:6px;height:6px;margin:0 8px 1px 0;background:var(--ink);vertical-align:middle}
.pat-0{background:var(--ink)}
.pat-1{background:repeating-conic-gradient(var(--ink) 0 25%,var(--paper) 0 50%) 0 0/4px 4px}
.pat-2{background:repeating-linear-gradient(to bottom,var(--ink) 0 2px,var(--paper) 2px 4px)}
.pat-3{background:conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 0 0/8px 8px,conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 2px 2px/8px 8px,conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 4px 4px/8px 8px,conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 6px 6px/8px 8px,var(--paper)}
.pat-4{background:conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 0 0/4px 4px,var(--paper)}
.pat-5{background:repeating-linear-gradient(to right,var(--ink) 0 2px,var(--paper) 2px 4px)}
.masthead{display:flex;align-items:center;flex-wrap:wrap;gap:8px 12px;padding-bottom:14px;border-bottom:2px solid var(--ink)}
.wordmark{margin-left:-4px;font:400 17px/1 var(--pixel);text-transform:uppercase;letter-spacing:.04em;text-decoration:none;padding:3px 4px}
.site-nav{display:flex;flex-wrap:wrap;gap:2px;margin-left:auto}
.site-nav a{display:inline-flex;align-items:center;min-height:32px;padding:0 8px;font:400 12px/1 var(--pixel);text-transform:uppercase;text-decoration:none}
.site-nav a[aria-current="page"]{background:var(--ink);color:var(--paper)}
.hero{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(280px,.7fr);gap:32px 56px;align-items:end;padding:56px 0 44px}
.hero h1{margin-top:14px}
.intro{margin-top:20px;max-width:54ch;color:var(--ink-soft)}
.avatar{width:max-content;margin:0 0 28px;border:2px solid var(--ink);box-shadow:6px 6px 0 var(--ink);background:var(--paper)}
.avatar-head{padding:5px 10px 4px;background:var(--ink);color:var(--paper);font:400 11px/1.4 var(--pixel);text-transform:uppercase}
.avatar-screen{padding:6px;background:#ffffff;color:#111111}
.avatar-screen svg{display:block;width:128px;height:128px;fill:currentColor;shape-rendering:crispEdges}
.now{border:2px solid var(--ink);background:var(--paper)}
.now-head{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:6px 12px 5px;background:var(--ink);color:var(--paper)}
.now-head h2{font:400 12px/1.4 var(--pixel);text-transform:uppercase}
.now-head span{font:400 11px/1.4 var(--mono)}
.facts{margin:0;padding:4px 14px}
.facts div{display:grid;grid-template-columns:78px minmax(0,1fr);gap:10px;padding:8px 0}
.facts div+div{border-top:1px dashed var(--muted)}
.facts dt{font:400 11px/1.9 var(--pixel);text-transform:uppercase;color:var(--muted)}
.facts dd{margin:0;font-size:13.5px;line-height:1.6;overflow-wrap:anywhere}
.figure{margin:0;border:2px solid var(--ink);box-shadow:6px 6px 0 var(--ink);background:var(--paper)}
.figure-head{display:flex;align-items:center;gap:10px;padding:7px 10px;border-bottom:2px solid var(--ink)}
.fig-label{font:400 13px/1 var(--pixel);text-transform:uppercase;letter-spacing:.04em}
.figure-rule{flex:1;height:10px;background:repeating-linear-gradient(to bottom,var(--ink) 0 2px,transparent 2px 4px)}
.fig-range{font:400 11px/1 var(--pixel);text-transform:uppercase}
.replay{width:26px;height:26px;padding:0;border:2px solid var(--ink);background:var(--paper);color:var(--ink);font:500 15px/1 var(--mono);cursor:pointer}
.replay:hover{background:var(--ink);color:var(--paper)}
.tl-chart{padding:18px 16px 6px;background-image:repeating-linear-gradient(to right,transparent 0 118px,var(--faint) 118px 119px)}
.tl-row{display:grid;grid-template-columns:110px minmax(0,1fr);gap:12px;align-items:center;padding:8px 0}
.tl-row .tl-name{font:500 15px/1.2 var(--display)}
.tl-row .tl-span{font:400 11px/1.4 var(--mono);color:var(--muted)}
.tl-bar{height:12px;border:2px solid var(--ink)}
.tl-years{display:flex;justify-content:space-between;padding:6px 16px 10px;font:400 11px/1 var(--pixel);color:var(--muted)}
.tl-legend{display:flex;flex-wrap:wrap;gap:6px 18px;margin:0;padding:8px 14px 10px;list-style:none;font:400 12px/1.4 var(--mono);color:var(--muted)}
.tl-legend li{display:inline-flex;align-items:center;gap:7px}
.key-bar{width:22px;height:8px;border:2px solid var(--ink)}
.key-dash{width:22px;height:2px;background:repeating-linear-gradient(to right,var(--ink) 0 6px,transparent 6px 8px)}
.key-mark{width:10px;height:10px;border:2px solid var(--ink);background:var(--paper)}
.lens{min-height:104px;padding:12px 16px 14px;border-top:2px solid var(--ink)}
.lens-kicker{display:inline-block;padding:1px 6px;margin-left:-6px;font:400 11px/1.6 var(--pixel);text-transform:uppercase;color:var(--muted)}
.lens.on .lens-kicker{background:var(--ink);color:var(--paper)}
.lens-title{margin-top:4px;font:500 20px/1.3 var(--display)}
.lens-meta{margin-top:4px;max-width:80ch;font-size:13px;line-height:1.6;color:var(--ink-soft)}
.index{margin-top:48px;border-top:2px solid var(--ink)}
.index a{display:grid;grid-template-columns:18px auto minmax(0,1fr);align-items:baseline;gap:10px;min-height:48px;padding:10px 10px 10px 6px;border-bottom:1px solid var(--ink);text-decoration:none}
.index .cur{font:400 14px/1 var(--pixel);visibility:hidden}
.index .name{font:500 24px/1.2 var(--display)}
.index .what{justify-self:end;font-size:12.5px;color:var(--muted);text-align:right}
.index a:hover,.index a:focus-visible{background:var(--ink);color:var(--paper);outline:none}
.index a:hover .what,.index a:focus-visible .what{color:var(--paper)}
.index a:hover .cur,.index a:focus-visible .cur{visibility:visible;animation:blink 1.1s steps(1) infinite}
.vis{margin-top:48px;border:2px solid var(--ink);box-shadow:6px 6px 0 var(--ink);background:var(--paper)}
.vis-head{display:flex;align-items:center;gap:7px;padding:7px 10px;border-bottom:2px solid var(--ink);font:400 11px/1 var(--pixel);text-transform:uppercase}
.vis-head::before{content:"";width:8px;height:8px;background:var(--ink);animation:blink 1.1s steps(1) infinite}
.vis-body{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(260px,.7fr)}
.vis-stage{min-width:0;border-right:2px solid var(--ink);padding:16px}
.globe-standin{aspect-ratio:1;max-width:320px;margin:0 auto;border:2px solid var(--ink);background-image:radial-gradient(var(--ink) 1px,transparent 1.5px);background-size:10px 10px}
.vis-side{display:flex;flex-direction:column;min-width:0}
.vis-total{padding:16px 18px 14px;border-bottom:2px solid var(--ink)}
.vis-k{font:400 11px/1.6 var(--pixel);text-transform:uppercase;color:var(--muted)}
.vis-num{margin-top:8px;font:400 68px/1 var(--tally);font-variant-numeric:tabular-nums;white-space:nowrap}
.vis-facts{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));margin:0}
.vis-facts div{padding:10px 14px 12px 18px}
.vis-facts div+div{border-left:1px dashed var(--muted);padding-left:14px}
.vis-facts dt{font:400 10px/1.6 var(--pixel);text-transform:uppercase;color:var(--muted)}
.vis-facts dd{margin:2px 0 0;font:400 29px/1.1 var(--tally);font-variant-numeric:tabular-nums}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px;margin-top:48px}
.card{border:2px solid var(--ink);background:var(--paper)}
.card h3{padding:6px 12px 5px;background:var(--ink);color:var(--paper);font:400 12px/1.4 var(--pixel);text-transform:uppercase}
.card ul{list-style:none;margin:0;padding:10px 14px 14px;display:grid;gap:6px}
.card li{position:relative;padding-left:16px;font-size:14px}
.card li::before{content:"";position:absolute;left:0;top:.62em;width:6px;height:6px;background:var(--ink)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;min-height:36px;padding:0 16px;border:2px solid var(--ink);background:var(--paper);color:var(--ink);font:400 12px/1 var(--pixel);text-transform:uppercase;cursor:pointer;transition:background .15s steps(2),color .15s steps(2)}
.btn:hover{background:var(--ink);color:var(--paper)}
.btn-solid{background:var(--ink);color:var(--paper)}
.btn-solid:hover{background:var(--paper);color:var(--ink)}
.badge{display:inline-flex;align-items:center;padding:3px 7px 2px;background:var(--ink);color:var(--paper);font:400 11px/1.4 var(--pixel);text-transform:uppercase}
.input{height:40px;width:100%;border:2px solid var(--ink);background:var(--paper);padding:0 12px;font:400 14px/1 var(--mono);color:var(--ink)}
.input::placeholder{color:var(--muted)}
.input:focus{outline:none;box-shadow:0 0 0 3px var(--faint)}
.footer{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-top:48px;padding-top:14px;border-top:2px solid var(--ink)}
.social{display:flex;gap:6px;margin-left:-6px}
.social a{display:inline-flex;justify-content:center;align-items:center;min-width:36px;height:36px;color:var(--ink);text-decoration:none;font:400 11px/1 var(--pixel)}
.social a:hover{background:var(--ink);color:var(--paper)}
.theme-toggle{gap:8px;padding:0 10px;border:2px solid var(--ink);background:none;cursor:pointer;font:400 11px/1 var(--pixel);text-transform:uppercase;color:var(--ink);min-height:36px}
.theme-toggle:hover{background:var(--ink);color:var(--paper)}
@keyframes blink{50%{opacity:0}}
@keyframes flip{0%,33%{background:var(--ink);color:var(--paper)}34%,66%{background:none;color:inherit}67%,99%{background:var(--ink);color:var(--paper)}}
@keyframes type{from{clip-path:inset(0 100% 0 0)}to{clip-path:inset(0)}}
@media (max-width:900px){
  .hero{grid-template-columns:1fr;align-items:start;padding:40px 0 36px}
  .hero h1{font-size:44px}
  .vis-body{grid-template-columns:1fr}
  .vis-stage{border-right:0;border-bottom:2px solid var(--ink)}
}
@media (max-width:520px){
  main{padding:18px 16px 32px}
  .hero h1{font-size:34px}
  .facts div{grid-template-columns:70px minmax(0,1fr)}
  .figure,.vis{box-shadow:4px 4px 0 var(--ink)}
  .index .name{font-size:20px}
  .index .what{font-size:11.5px}
  .vis-num{font-size:54px}
  .social a,.theme-toggle{min-width:44px;height:44px}
}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation:none!important;transition:none!important}
}
```

- **Button:** `.btn` — 2px ink border, paper fill, 12px Silkscreen uppercase, min-height 36px; hover inverts (ink fill, paper text). The source inverts at 0ms; the starter's `.15s steps(2)` colour step is a labelled adaptation — drop it for exact fidelity. `.btn-solid` starts inverted and inverts back on hover. One primary action per view.
- **Card:** `.card` — 2px ink border, paper fill, radius 0, **no shadow**; `h3` is a black header bar (12px pixel, uppercase). Reading/kitchen cards use this.
- **Badge:** `.badge` — ink fill, paper text, 11px pixel uppercase, radius 0.
- **Input:** `.input` — 40px, 2px ink border, paper fill, IBM Plex Mono 14px; focus is a 3px `--faint` halo (decorative — the halo is not text).
- **Masthead:** `.masthead` — wordmark 17px Silkscreen uppercase + right-aligned nav (12px pixel), 2px bottom rule.
- **Avatar:** `.avatar` — 2px border, 6px hard shadow; `.avatar-head` black bar with pixel label; `.avatar-screen` is **always black-on-white** (`#ffffff`/`#111111`) in both themes — a small lit display, so the portrait stays dark in dark mode too. The source portrait is personal content (not MIT) — draw your own pixel portrait; the starter uses a generic placeholder face.
- **Now box:** `.now` — 2px border, black `.now-head`, `.facts` dl with a 78px pixel `dt` column and 1px dashed separators.
- **Figure window:** `.figure` — 2px border, 6px hard shadow; `.figure-head` with pixel label + striped `.figure-rule` + range + `↻` replay button; `.lens` below with a black kicker when on.
- **Index menu:** `.index` — 48px rows, 24px Pixelify name left, muted `what` right, 1px bottom rules; hover/focus inverts the row and shows a blinking `>`.
- **Visitors:** `.vis` — 2px border, 6px hard shadow; blinking square status dot; 68px Jersey 15 total, 3-column facts (29px Jersey 15), dot-grid globe stand-in.

**Application — settings dialog (not in the source; validates the taste generalizes).** Built only from §2 values + the Rules: a 2px ink frame with `6px 6px 0` shadow on paper, black head bar (12px Silkscreen `SETTINGS` + square close button that inverts on hover), rows separated by 1px dashed `--muted`, each row a Silkscreen 11px label left and a square toggle right — off = paper with 2px border, on = `pat-0` solid ink with a paper square cut out (state by fill pattern, never colour); the danger row uses `pat-1` checker instead of red. Footer: `.btn` Cancel + `.btn-solid` Save, both invert on hover at 0ms, radius 0, focus outline 2px offset 3px. If a new component cannot be drawn with ink, paper, dither and inversion alone, it does not belong in this style.

## 6. Dark / light handling

- Theme switch is a `data-theme` attribute on `:root` (`:root[data-theme="dark"]`), plus `prefers-color-scheme: dark` when no explicit theme is set (`:root:not([data-theme="light"])`). The source toggles the attribute with JS; a static page can set it in the HTML instead.
- Tokens are defined twice — `:root` (light) and the dark block — exactly as in §2. Components only ever reference the semantic `--paper` / `--ink` / `--ink-soft` / `--muted` / `--faint` variables, never a hardcoded hex, except the avatar screen, which is fixed `#ffffff`/`#111111` in both themes by design.
- `--faint` is decorative in both themes: dotted grid lines and the input focus halo only. Never text, never a fill that carries meaning.
- Honor `prefers-reduced-motion` (collapse all animation/transition to none).

## 7. Do / Don't

**Do**
- Start from the §2 token block, never from a default palette.
- Use dither density for tone — denser pattern = darker, never a gray fill.
- Keep the signature detail from §4 visible in every page (dither bars, black header bars, invert rows).
- Invert on hover, everywhere: links, rows, buttons, nav. One move, no new colour.
- Step the motion (`steps(1)` / `steps(2)` / `steps(3)`); test both themes; hit targets ≥36px (44px on ≤520px); focus ring on every interactive element.

**Don't**
- Don't add any colour — not even a gray fill or a coloured accent. If it needs emphasis, invert it or dither it denser.
- Don't use `border-radius` — anywhere, for anything. No rounded corners, no pill buttons, no circular dots (status dots are squares).
- Don't use `--faint` for text, and don't use Silkscreen for body copy or for the tally numbers (Silkscreen's `5` reads as `S` — use Jersey 15).
- Don't smooth the motion — no `ease`, no linear fades; every transition is stepped.
- Don't fake the JS parts as CSS — the timeline, sky and globe are JS; use the static stand-ins in §8.

## 8. Standalone starter template (copy-paste)

A demo page in this style alone — masthead, hero + avatar, Now box, figure window with dither bars, index menu, visitors tally, cards, footer. Save as `index.html` and open it. Pure HTML/CSS: no script. (The theme toggle button is decorative in this static demo — switch themes by adding `data-theme="dark"` to `<html>`; the source toggles that attribute with JS. The pixel portrait is a generic placeholder — draw your own; the source portrait is personal content, not part of the MIT code.)

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">
<title>One-Bit Pixel — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&family=Jersey+15&family=Pixelify+Sans:wght@400;500;600&family=Silkscreen&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  color-scheme:light;
  --paper:#ffffff; --ink:#111111; --ink-soft:#3a3a3a; --muted:#666666; --faint:#c8c8c8;
  --pixel:"Silkscreen","Courier New",monospace;
  --display:"Pixelify Sans","Silkscreen",ui-monospace,monospace;
  --mono:"IBM Plex Mono",ui-monospace,Menlo,Consolas,monospace;
  --tally:"Jersey 15","Silkscreen",ui-monospace,monospace;
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    color-scheme:dark;
    --paper:#0e0e0e; --ink:#f0f0f0; --ink-soft:#cccccc; --muted:#9b9b9b; --faint:#3c3c3c;
  }
}
:root[data-theme="dark"]{
  color-scheme:dark;
  --paper:#0e0e0e; --ink:#f0f0f0; --ink-soft:#cccccc; --muted:#9b9b9b; --faint:#3c3c3c;
}
body{margin:0;background:var(--paper);color:var(--ink);
  font:400 15px/1.7 var(--mono);-webkit-font-smoothing:antialiased}
main{max-width:1040px;margin:0 auto;padding:28px 32px 40px}
h1,h2,h3{margin:0;font-family:var(--display);font-weight:500;letter-spacing:0}
h1{font-size:54px;line-height:1.06}
h2{font-size:26px;line-height:1.2}
p{margin:0}
a{color:var(--ink);text-decoration-thickness:2px;text-underline-offset:4px}
a:hover{background:var(--ink);color:var(--paper);text-decoration:none}
::selection{background:var(--ink);color:var(--paper)}
:focus-visible{outline:2px solid var(--ink);outline-offset:3px}
.muted{color:var(--muted)}
.mono{font:400 12px/1.6 var(--mono);color:var(--muted)}
.eyebrow{font:400 12px/1.6 var(--pixel);text-transform:uppercase;letter-spacing:.06em;color:var(--muted)}
.eyebrow::before{content:"";display:inline-block;width:6px;height:6px;margin:0 8px 1px 0;background:var(--ink);vertical-align:middle}
.pat-0{background:var(--ink)}
.pat-1{background:repeating-conic-gradient(var(--ink) 0 25%,var(--paper) 0 50%) 0 0/4px 4px}
.pat-2{background:repeating-linear-gradient(to bottom,var(--ink) 0 2px,var(--paper) 2px 4px)}
.pat-3{background:conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 0 0/8px 8px,conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 2px 2px/8px 8px,conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 4px 4px/8px 8px,conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 6px 6px/8px 8px,var(--paper)}
.pat-4{background:conic-gradient(at 2px 2px,#0000 75%,var(--ink) 0) 0 0/4px 4px,var(--paper)}
.pat-5{background:repeating-linear-gradient(to right,var(--ink) 0 2px,var(--paper) 2px 4px)}
.masthead{display:flex;align-items:center;flex-wrap:wrap;gap:8px 12px;padding-bottom:14px;border-bottom:2px solid var(--ink)}
.wordmark{margin-left:-4px;font:400 17px/1 var(--pixel);text-transform:uppercase;letter-spacing:.04em;text-decoration:none;padding:3px 4px}
.site-nav{display:flex;flex-wrap:wrap;gap:2px;margin-left:auto}
.site-nav a{display:inline-flex;align-items:center;min-height:32px;padding:0 8px;font:400 12px/1 var(--pixel);text-transform:uppercase;text-decoration:none}
.site-nav a[aria-current="page"]{background:var(--ink);color:var(--paper)}
.hero{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(280px,.7fr);gap:32px 56px;align-items:end;padding:56px 0 44px}
.hero h1{margin-top:14px}
.intro{margin-top:20px;max-width:54ch;color:var(--ink-soft)}
.avatar{width:max-content;margin:0 0 28px;border:2px solid var(--ink);box-shadow:6px 6px 0 var(--ink);background:var(--paper)}
.avatar-head{padding:5px 10px 4px;background:var(--ink);color:var(--paper);font:400 11px/1.4 var(--pixel);text-transform:uppercase}
.avatar-screen{padding:6px;background:#ffffff;color:#111111}
.avatar-screen svg{display:block;width:128px;height:128px;fill:currentColor;shape-rendering:crispEdges}
.now{border:2px solid var(--ink);background:var(--paper)}
.now-head{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:6px 12px 5px;background:var(--ink);color:var(--paper)}
.now-head h2{font:400 12px/1.4 var(--pixel);text-transform:uppercase}
.now-head span{font:400 11px/1.4 var(--mono)}
.facts{margin:0;padding:4px 14px}
.facts div{display:grid;grid-template-columns:78px minmax(0,1fr);gap:10px;padding:8px 0}
.facts div+div{border-top:1px dashed var(--muted)}
.facts dt{font:400 11px/1.9 var(--pixel);text-transform:uppercase;color:var(--muted)}
.facts dd{margin:0;font-size:13.5px;line-height:1.6;overflow-wrap:anywhere}
.figure{margin:0;border:2px solid var(--ink);box-shadow:6px 6px 0 var(--ink);background:var(--paper)}
.figure-head{display:flex;align-items:center;gap:10px;padding:7px 10px;border-bottom:2px solid var(--ink)}
.fig-label{font:400 13px/1 var(--pixel);text-transform:uppercase;letter-spacing:.04em}
.figure-rule{flex:1;height:10px;background:repeating-linear-gradient(to bottom,var(--ink) 0 2px,transparent 2px 4px)}
.fig-range{font:400 11px/1 var(--pixel);text-transform:uppercase}
.replay{width:26px;height:26px;padding:0;border:2px solid var(--ink);background:var(--paper);color:var(--ink);font:500 15px/1 var(--mono);cursor:pointer}
.replay:hover{background:var(--ink);color:var(--paper)}
.tl-chart{padding:18px 16px 6px;background-image:repeating-linear-gradient(to right,transparent 0 118px,var(--faint) 118px 119px)}
.tl-row{display:grid;grid-template-columns:110px minmax(0,1fr);gap:12px;align-items:center;padding:8px 0}
.tl-row .tl-name{font:500 15px/1.2 var(--display)}
.tl-row .tl-span{font:400 11px/1.4 var(--mono);color:var(--muted)}
.tl-bar{height:12px;border:2px solid var(--ink)}
.tl-years{display:flex;justify-content:space-between;padding:6px 16px 10px;font:400 11px/1 var(--pixel);color:var(--muted)}
.tl-legend{display:flex;flex-wrap:wrap;gap:6px 18px;margin:0;padding:8px 14px 10px;list-style:none;font:400 12px/1.4 var(--mono);color:var(--muted)}
.tl-legend li{display:inline-flex;align-items:center;gap:7px}
.key-bar{width:22px;height:8px;border:2px solid var(--ink)}
.key-dash{width:22px;height:2px;background:repeating-linear-gradient(to right,var(--ink) 0 6px,transparent 6px 8px)}
.key-mark{width:10px;height:10px;border:2px solid var(--ink);background:var(--paper)}
.lens{min-height:104px;padding:12px 16px 14px;border-top:2px solid var(--ink)}
.lens-kicker{display:inline-block;padding:1px 6px;margin-left:-6px;font:400 11px/1.6 var(--pixel);text-transform:uppercase;color:var(--muted)}
.lens.on .lens-kicker{background:var(--ink);color:var(--paper)}
.lens-title{margin-top:4px;font:500 20px/1.3 var(--display)}
.lens-meta{margin-top:4px;max-width:80ch;font-size:13px;line-height:1.6;color:var(--ink-soft)}
.index{margin-top:48px;border-top:2px solid var(--ink)}
.index a{display:grid;grid-template-columns:18px auto minmax(0,1fr);align-items:baseline;gap:10px;min-height:48px;padding:10px 10px 10px 6px;border-bottom:1px solid var(--ink);text-decoration:none}
.index .cur{font:400 14px/1 var(--pixel);visibility:hidden}
.index .name{font:500 24px/1.2 var(--display)}
.index .what{justify-self:end;font-size:12.5px;color:var(--muted);text-align:right}
.index a:hover,.index a:focus-visible{background:var(--ink);color:var(--paper);outline:none}
.index a:hover .what,.index a:focus-visible .what{color:var(--paper)}
.index a:hover .cur,.index a:focus-visible .cur{visibility:visible;animation:blink 1.1s steps(1) infinite}
.vis{margin-top:48px;border:2px solid var(--ink);box-shadow:6px 6px 0 var(--ink);background:var(--paper)}
.vis-head{display:flex;align-items:center;gap:7px;padding:7px 10px;border-bottom:2px solid var(--ink);font:400 11px/1 var(--pixel);text-transform:uppercase}
.vis-head::before{content:"";width:8px;height:8px;background:var(--ink);animation:blink 1.1s steps(1) infinite}
.vis-body{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(260px,.7fr)}
.vis-stage{min-width:0;border-right:2px solid var(--ink);padding:16px}
.globe-standin{aspect-ratio:1;max-width:320px;margin:0 auto;border:2px solid var(--ink);background-image:radial-gradient(var(--ink) 1px,transparent 1.5px);background-size:10px 10px}
.vis-side{display:flex;flex-direction:column;min-width:0}
.vis-total{padding:16px 18px 14px;border-bottom:2px solid var(--ink)}
.vis-k{font:400 11px/1.6 var(--pixel);text-transform:uppercase;color:var(--muted)}
.vis-num{margin-top:8px;font:400 68px/1 var(--tally);font-variant-numeric:tabular-nums;white-space:nowrap}
.vis-facts{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));margin:0}
.vis-facts div{padding:10px 14px 12px 18px}
.vis-facts div+div{border-left:1px dashed var(--muted);padding-left:14px}
.vis-facts dt{font:400 10px/1.6 var(--pixel);text-transform:uppercase;color:var(--muted)}
.vis-facts dd{margin:2px 0 0;font:400 29px/1.1 var(--tally);font-variant-numeric:tabular-nums}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px;margin-top:48px}
.card{border:2px solid var(--ink);background:var(--paper)}
.card h3{padding:6px 12px 5px;background:var(--ink);color:var(--paper);font:400 12px/1.4 var(--pixel);text-transform:uppercase}
.card ul{list-style:none;margin:0;padding:10px 14px 14px;display:grid;gap:6px}
.card li{position:relative;padding-left:16px;font-size:14px}
.card li::before{content:"";position:absolute;left:0;top:.62em;width:6px;height:6px;background:var(--ink)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;min-height:36px;padding:0 16px;border:2px solid var(--ink);background:var(--paper);color:var(--ink);font:400 12px/1 var(--pixel);text-transform:uppercase;cursor:pointer;transition:background .15s steps(2),color .15s steps(2)}
.btn:hover{background:var(--ink);color:var(--paper)}
.btn-solid{background:var(--ink);color:var(--paper)}
.btn-solid:hover{background:var(--paper);color:var(--ink)}
.badge{display:inline-flex;align-items:center;padding:3px 7px 2px;background:var(--ink);color:var(--paper);font:400 11px/1.4 var(--pixel);text-transform:uppercase}
.input{height:40px;width:100%;border:2px solid var(--ink);background:var(--paper);padding:0 12px;font:400 14px/1 var(--mono);color:var(--ink)}
.input::placeholder{color:var(--muted)}
.input:focus{outline:none;box-shadow:0 0 0 3px var(--faint)}
.footer{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-top:48px;padding-top:14px;border-top:2px solid var(--ink)}
.social{display:flex;gap:6px;margin-left:-6px}
.social a{display:inline-flex;justify-content:center;align-items:center;min-width:36px;height:36px;color:var(--ink);text-decoration:none;font:400 11px/1 var(--pixel)}
.social a:hover{background:var(--ink);color:var(--paper)}
.theme-toggle{gap:8px;padding:0 10px;border:2px solid var(--ink);background:none;cursor:pointer;font:400 11px/1 var(--pixel);text-transform:uppercase;color:var(--ink);min-height:36px}
.theme-toggle:hover{background:var(--ink);color:var(--paper)}
@keyframes blink{50%{opacity:0}}
@keyframes flip{0%,33%{background:var(--ink);color:var(--paper)}34%,66%{background:none;color:inherit}67%,99%{background:var(--ink);color:var(--paper)}}
@keyframes type{from{clip-path:inset(0 100% 0 0)}to{clip-path:inset(0)}}
@media (max-width:900px){
  .hero{grid-template-columns:1fr;align-items:start;padding:40px 0 36px}
  .hero h1{font-size:44px}
  .vis-body{grid-template-columns:1fr}
  .vis-stage{border-right:0;border-bottom:2px solid var(--ink)}
}
@media (max-width:520px){
  main{padding:18px 16px 32px}
  .hero h1{font-size:34px}
  .facts div{grid-template-columns:70px minmax(0,1fr)}
  .figure,.vis{box-shadow:4px 4px 0 var(--ink)}
  .index .name{font-size:20px}
  .index .what{font-size:11.5px}
  .vis-num{font-size:54px}
  .social a,.theme-toggle{min-width:44px;height:44px}
}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation:none!important;transition:none!important}
}
</style>
</head>
<body>
  <main>
    <header class="masthead">
      <a class="wordmark" href="#">One-Bit Pixel</a>
      <nav class="site-nav" aria-label="Site">
        <a href="#" aria-current="page">About</a><a href="#">Reading</a><a href="#">Kitchen</a><a href="#">Chapters</a><a href="#">Visitors</a>
      </nav>
    </header>
    <section class="hero">
      <div class="hero-text">
        <figure class="avatar">
          <div class="avatar-head">Pixel · 128 × 128</div>
          <div class="avatar-screen"><svg viewBox="0 0 8 8" role="img" aria-label="Pixel portrait (placeholder — draw your own)"><rect x="1" y="0" width="6" height="1"/><rect x="0" y="1" width="8" height="1"/><rect x="1" y="2" width="1" height="1"/><rect x="6" y="2" width="1" height="1"/><rect x="2" y="3" width="1" height="1"/><rect x="5" y="3" width="1" height="1"/><rect x="1" y="5" width="1" height="1"/><rect x="6" y="5" width="1" height="1"/><rect x="2" y="6" width="4" height="1"/></svg></div>
        </figure>
        <p class="eyebrow">A personal index</p>
        <h1>Hi, I&rsquo;m One-Bit.</h1>
        <p class="intro">I read history, cook and bake, ride my bike, and take long walks. This is where I keep track of it all.</p>
      </div>
      <section class="now" aria-labelledby="now-title">
        <div class="now-head"><h2 id="now-title">Now</h2><span>Updated Dec 2026</span></div>
        <dl class="facts">
          <div><dt>Reading</dt><dd>Meditations, by Marcus Aurelius</dd></div>
          <div><dt>Baking</dt><dd>Working on a low-fat, high-protein sandwich loaf</dd></div>
          <div><dt>Riding</dt><dd>Aiming for 20.27 km (12.6 mi) on New Year&rsquo;s Eve</dd></div>
          <div><dt>Thinking</dt><dd>Figuring out who I am and what I really want</dd></div>
          <div><dt>Weather</dt><dd>Shanghai · clear night</dd></div>
        </dl>
      </section>
    </section>
    <figure class="figure">
      <div class="figure-head"><span class="fig-label">Timeline</span><span class="figure-rule" aria-hidden="true"></span><span class="fig-range">2020 &rarr; now</span><button class="replay" type="button" aria-label="Play the timeline again">&#8635;</button></div>
      <div class="tl-chart">
        <div class="tl-row"><div><p class="tl-name">College</p><p class="tl-span">2020&ndash;2024</p></div><div class="tl-bar pat-1" style="width:72%"></div></div>
        <div class="tl-row"><div><p class="tl-name">AI startup</p><p class="tl-span">Jul &ndash; Dec 2024</p></div><div class="tl-bar pat-2" style="width:22%;margin-left:72%"></div></div>
        <div class="tl-row"><div><p class="tl-name">Solo</p><p class="tl-span">2025 &rarr; now</p></div><div class="tl-bar pat-5" style="width:34%;margin-left:60%"></div></div>
      </div>
      <div class="tl-years"><span>2021</span><span>2022</span><span>2023</span><span>2024</span><span>2025</span><span>2026</span></div>
      <ul class="tl-legend"><li><span class="key-bar pat-1"></span>chapter</li><li><span class="key-dash"></span>habit</li><li><span class="key-mark"></span>personal best</li><li>Static stand-in — the live timeline is SVG + JS.</li></ul>
      <figcaption class="lens on">
        <p class="lens-kicker">Up close</p>
        <p class="lens-title">Hover over or tap the timeline.</p>
        <p class="lens-meta">Each bar is a chapter. The dashed lines are habits kept since before 2020. Dither, not gray, carries the tone.</p>
      </figcaption>
    </figure>
    <nav class="index" aria-label="Index">
      <a href="#"><span class="cur" aria-hidden="true">&gt;</span><span class="name">About</span><span class="what">a little about me</span></a>
      <a href="#"><span class="cur" aria-hidden="true">&gt;</span><span class="name">Reading</span><span class="what">books that stayed with me</span></a>
      <a href="#"><span class="cur" aria-hidden="true">&gt;</span><span class="name">Kitchen</span><span class="what">what I cook and bake</span></a>
      <a href="#"><span class="cur" aria-hidden="true">&gt;</span><span class="name">Chapters</span><span class="what">where I&rsquo;ve been</span></a>
      <a href="#"><span class="cur" aria-hidden="true">&gt;</span><span class="name">Visitors</span><span class="what">who&rsquo;s dropped by, and from where</span></a>
    </nav>
    <section class="vis" aria-labelledby="vis-title">
      <div class="vis-head"><span id="vis-title">Visitors</span></div>
      <div class="vis-body">
        <div class="vis-stage"><div class="globe-standin" role="img" aria-label="Dot-matrix globe, static stand-in — the live globe is JS canvas"></div><p class="mono" style="margin-top:12px">Every square is a city someone visited from. Static stand-in — the live globe is JS/canvas.</p></div>
        <div class="vis-side">
          <div class="vis-total"><p class="vis-k">Total visits</p><p class="vis-num">12,408</p></div>
          <dl class="vis-facts"><div><dt>Today</dt><dd>37</dd></div><div><dt>Countries</dt><dd>42</dd></div><div><dt>Cities</dt><dd>128</dd></div></dl>
          <div class="lens" style="border-top:0;min-height:0"><p class="lens-kicker">Up close</p><p class="lens-title" style="font-family:var(--tally);font-weight:400;font-size:24px">Shanghai</p><p class="lens-meta">Latest arrival — 2 minutes ago.</p></div>
        </div>
      </div>
    </section>
    <div class="cards">
      <section class="card"><h3>Reading</h3><ul><li>Meditations — Marcus Aurelius</li><li>The Design of Everyday Things</li><li>Kitchen Confidential</li></ul></section>
      <section class="card"><h3>Kitchen</h3><ul><li>Low-fat sandwich loaf</li><li>Hand-pulled noodles</li><li>Steamed buns</li></ul></section>
      <section class="card"><h3>Chapters</h3><ul><li>College, 2020&ndash;2024</li><li>AI startup, 2024</li><li>Solo, 2025 &rarr; now</li></ul></section>
    </div>
    <div style="display:flex;gap:12px;margin-top:48px;flex-wrap:wrap"><button class="btn btn-solid" type="button">Say hi</button><button class="btn" type="button">Read the index</button><span class="badge">1-bit · no gray</span></div>
    <div style="margin-top:16px"><input class="input" placeholder="Filter chapters, books, recipes&hellip;"></div>
    <footer class="footer">
      <div class="social"><a href="#" aria-label="Email">@</a><a href="#" aria-label="GitHub">GH</a><a href="#" aria-label="RSS">RSS</a></div>
      <span class="mono" style="margin-left:auto">Updated Dec 2026</span>
      <button class="theme-toggle" type="button">Dark</button>
    </footer>
  </main>
</body>
</html>
```

## 9. Reproduction prompt

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
1-bit 黑白像素风：白纸 #fff 黑墨 #111（亮）/ 黑纸 #0e0e0e 白墨 #f0f0f0（暗），纸面约占 88%、饱和度为零；零色彩、零圆角、零灰色填充，色调只用抖动图案 pat-0..5（4px 棋盘、2px 横线、8px 斜点阵、4px 圆点、2px 竖线）；2px 墨线边框 + 6px 6px 0 硬阴影（≤520px 时 4px）；四种字体分工不合并：Silkscreen 11-13px 大写像素标签、Pixelify Sans 500 标题、IBM Plex Mono 15/1.7 正文、Jersey 15 只做访客数字（Silkscreen 的 5 像 S）；标志件是带条纹标尺和 lens 的 figure 窗口；交互只有反色且 0ms 瞬时（悬停整行黑白互换 + 闪烁 > 光标），动效全部阶梯式（blink 1.1s steps(1)、flip .6s、type .7s steps(16)），禁止 ease；新组件只能用墨、纸、抖动、反色画出来，危险状态用棋盘格不用红色。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (light + dark, exact); no colour outside the token set.
2. Fonts per §3 — four roles, never collapsed; Silkscreen never for body copy or tally numbers.
3. Dither (§4) present wherever tone is needed; no gray fills.
4. Radius 0 everywhere; 2px ink borders; 6px hard shadow on figure windows (4px on ≤520px).
5. Invert on hover for links, index rows, buttons, nav — instantly, 0ms; blinking `>` on index rows.
6. Motion stepped only (`steps()`), never eased; `prefers-reduced-motion` kills it all.
7. `--faint` never used for text; `--ink`/`--muted` contrast ≥ 4.5:1 (ratios in §2).
8. Signature figure window present at full fidelity (head + striped rule + dither bars + lens); any new component passes the §5 Application test — ink, paper, dither, inversion only.
9. Check the page against the reference screenshots: [`assets/one-bit-pixel/home-light.png`](assets/one-bit-pixel/home-light.png) and [`assets/one-bit-pixel/home-dark.png`](assets/one-bit-pixel/home-dark.png).
10. JS parts (timeline, sky, globe) use the static stand-ins in §8 unless you add the real JS.
11. Credit line in the footer or README when building on this design (see the Source line at the top).

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the One-Bit Pixel style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
