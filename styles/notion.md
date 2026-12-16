# Notion — 温润文档派

> **元数据** — 温度：安静 · 适配媒介：长文讲解、文档、笔记式页面 · 纯 HTML 还原度：≈95% · 中文排印：中文标题可换思源宋体保衬线/无衬线分工；正文行高 1.8，单列 ≤680px

> Standalone style in the [html-styles](README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference image: see `assets/10-styles/` (the style’s reference image, 1170×3780).

![Notion — 文档感 · 温润暖灰](assets/10-styles/04-notion.jpg)

## 1. The "Notion" look, in a few sentences

隐去工具外壳，用纸感暖灰与舒适留白让内容成为主角。纯白底，提示块与引用用温润暖灰；正文用暖墨黑而非纯黑，阅读更柔和。弱化硬边框——分隔靠色块与留白，不是线。标题用人文衬线，正文用无衬线。

```text
Feels:  warm paper, zero chrome; the document is the interface; quiet enough to read for an hour.
Rules:
        - Paper `#FFFFFF`, warm-stone blocks `#F7F6F3`, borders `#E9E9E6`; separation is by block and whitespace, lines are last resort.
        - Ink is warm `#37352F`, never pure black; muted `#6F6E6B`; body 16px/1.7 in a single column of at most ~680px.
        - Headings are a humanist serif (Newsreader), body Inter — the serif/sans split is the brand, sizes are secondary.
        - Accent `#2383E2` appears only as links, the `/slash` hint and focus; small accent text uses derived `#155A9E`.
        - Radius 8px blocks / 12px cards, `box-shadow: none`; callouts are borderless warm-stone with a left icon.
        - Hover is a background tint to `#F7F6F3` in 100ms ≈; nothing lifts, scales or slides.
Swaps:  none required — Inter + Newsreader are both open (see §3).
Avoid:  hard dark borders, drop shadows, pure-black text, multi-column dashboard density, coloured banners, radius above 12px.
```

Use it for: docs, wikis, handbooks, long-form reading pages, note-taking products.
Do **not** use it as-is for: dense dashboards, data tables, or anything needing strong visual hierarchy beyond blocks and whitespace.

## 2. Color palette (exact tokens)

Primary theme — Light-first（原图主题）. These four tokens are exact:

| Token | Value | Role |
|---|---|---|
| `--bg` | `#FFFFFF` | Page background — 纯净纸白 |
| `--card` | `#F7F6F3` | Card surface — 温润暖灰 |
| `--border` | `#E9E9E6` | Borders — 纸纹淡线 |
| `--accent` | `#2383E2` | Accent, single focal colour — 笔记钴蓝 |
| `--fg` | `#37352F` | Body text |
| `--muted-fg` | `#6F6E6B` | Secondary text |

Contrast, primary theme (WCAG): `--fg` on `--bg` 12.26:1, on `--card` 11.35:1; `--muted-fg` on `--bg` 5.10:1, on `--card` 4.72:1 — all ≥ 4.5:1 (AA for body text). `--muted-fg` was adjusted from `#787774` to `#6F6E6B` to reach AA (see ratios below).

Measured audit (extract-taste `measure.mjs image`, reference card): paper cluster `#fefefe` 86.5%, warm-grey cluster `#e8e8e6` 6.8% + `#cdcdcb` 5.3% — the `#F7F6F3` card and `#E9E9E6` border sit inside those clusters; accent `#2383E2` is too small a share to cluster, as expected for a document surface. Tokens stand unchanged.

### Adapted opposite theme (labelled — NOT from the image)

The image gives one theme only (Light-first（原图主题）). The opposite theme below is an
adaptation for pages that need both themes: same accent, neutrals swapped to the
matching light/dark ramp. Do not cite these values as the image's palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#191919` | Page background (adapted) |
| `--card` | `#1F1F1E` | Card surface (adapted) |
| `--border` | `#3A3835` | Borders (adapted) |
| `--accent` | `#2383E2` | Accent — unchanged |
| `--fg` | `#F7F6F3` | Body text (adapted) |
| `--muted-fg` | `#9B9A97` | Secondary text (adapted) |

## 3. Typography

- **Fonts: Inter + Newsreader** (`INTER + SERIF · WARM STONE · BLOCK FLOW · ZERO CHROME`).
- Body / headings: `"Inter", system-ui, sans-serif`; numbers, timestamps and labels: `ui-monospace, SFMono-Regular, Menlo, monospace`.
- Scale: Display 32px/1.15/600 (Newsreader serif) · Title 24px/1.25/600 · Heading 18px/1.35/600 · Body 16px/1.7/400 · Caption 13px/1.5/400
- Body line-height 1.7 for long reading; single column max ~680px. Sizes are a starter default — the reference gives the serif/sans split and the generous whitespace, not sizes.
- Headings slightly negative letter-spacing (`-0.02em`); small uppercase labels get positive spacing; numbers are tabular / monospace where the image shows them.
- Headings use Newsreader (Google Fonts) as the humanist serif; body stays Inter.

## 4. Signature details

Callout（提示块）：暖灰底 `#F7F6F3`、8px 圆角、左侧一个 ⓘ 图标，无边框。待办清单：方形复选框（勾选后文字加删除线），未勾选的框是 1px 淡线。输入提示是 `Type / for blocks`，斜杠命令的 hint 用浅蓝底小标签。单栏居中，最大宽度约 680px，行距 1.7。

**Signature moment — the block page with a callout.** A single ~680px column on white: serif title, 16px/1.7 warm-ink body, and one borderless `#F7F6F3` callout (8px radius, ⓘ icon at the left, no border, no shadow) breaking the text flow; below it a to-do list with square checkboxes (1px淡线 unchecked, filled + strikethrough checked) and the ghost hint `Type / for blocks` with its pale-blue `/slash` tag. Nothing frames the page — no top bar shadow, no card around the document. If a border or shadow appears around the whole column, it stops being this style.

**States & motion.** Hover: block/row background tints to `#F7F6F3` ≈100ms, cursor stays text over prose. Press: tint deepens one step (`#E9E9E6`) ≈, no movement. Focus-visible: 2px accent outline, 2px offset; the slash menu's selected item is the warm-stone fill, not blue. Checked to-do: filled square + `line-through` + muted text. Disabled: muted text, no tint on hover. Motion: background tints only, ≤150ms; blocks do not animate in, menus appear without slide ≈.

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

Derived token `--accent-text: #155A9E` (not from the reference): used for the small `/slash` tag — 5.70–7.03:1. The raw accent as text is 3.59–3.88:1 and fails AA.

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Inter", system-ui, sans-serif; --serif:"Newsreader", Georgia, serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#FFFFFF; --card:#F7F6F3; --border:#E9E9E6; --accent:#2383E2;
  --accent-text:#155A9E;
  --fg:#37352F; --muted-fg:#6F6E6B;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-family:var(--serif);font-size:32px;line-height:1.15;margin:16px 0 8px;font-weight:600}
h2{font-family:var(--serif);font-size:24px;line-height:1.25;font-weight:600}
h3{font-size:18px;line-height:1.35;font-weight:600}
p{line-height:1.7}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.info-i{display:inline-flex;align-items:center;justify-content:center;width:18px;height:18px;border-radius:50%;border:1.5px solid var(--muted-fg);color:var(--muted-fg);font:700 12px/1 var(--sans);flex:none}
.callout{display:flex;gap:10px;align-items:flex-start;background:var(--card);
  border-radius:8px;padding:14px 16px;font-size:15px;line-height:1.6}
.todo{list-style:none;margin:0;padding:0;font-size:15px;line-height:1.7}
.todo li{padding:6px 0 6px 28px;position:relative}
.todo li::before{content:"";position:absolute;left:0;top:9px;width:16px;height:16px;
  border:1px solid var(--border);border-radius:3px;background:#fff}
.todo li.done{color:var(--muted-fg);text-decoration:line-through}
.todo li.done::before{background:var(--accent);border-color:var(--accent);content:"✓";color:#fff;font-size:11px;line-height:16px;text-align:center}
.slash{display:inline-block;padding:2px 8px;border-radius:4px;font:500 12px/1.6 var(--mono);
  background:#DCE9F7;color:var(--accent-text)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:8px;border:1px solid transparent;
  font:500 14px/1 var(--sans);cursor:pointer;box-shadow:none;
  background:var(--accent);color:#fff;transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border)}
.btn-outline:hover{background:var(--card)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:12px;padding:20px;box-shadow:none}
.badge{display:inline-flex;align-items:center;border-radius:6px;
  padding:2px 10px;font:500 12px/1.6 var(--sans);
  background:var(--card);color:var(--muted-fg);border:1px solid var(--border)}
.input{height:40px;width:100%;border-radius:8px;border:1px solid var(--border);
  background:#fff;padding:0 12px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 25%, transparent)}
.btn:active{opacity:.85}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.btn:disabled{opacity:.5;cursor:not-allowed}
.row{transition:background .1s ease-out}
.row:hover{background:var(--card)}
.row[aria-selected="true"]{background:var(--card)}
```

- **Button:** `.btn` — accent fill `#2383E2`, white text, 8px radius, **no shadow**; `.btn-outline` — transparent with a 1px `#E9E9E6` border.
- **Card:** `.card` — warm-stone `#F7F6F3` fill, 1px `#E9E9E6` border, 12px radius, **no shadow**; `.callout` is the borderless variant (§4).
- **Badge:** `.badge` — warm-stone fill, muted text, 6px radius, 1px weak border.
- **Input:** `.input` — 40px, white fill, 8px radius, 1px weak border; focus ring is the accent at 25%.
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

### Application — share dialog (not in the reference)

A 480px-max dialog on white, 12px radius, 1px `#E9E9E6` border, no shadow (a hairline + dimmed backdrop does the separation): serif title 20px, invite input 40px with the 25%-accent focus ring, member rows 40px high with warm-stone hover tint, permission shown as a 6px-radius warm-stone badge, one `.btn` (Send invite) and text-only Cancel. No coloured header, no icon medallion. Check: warm ink, serif title, separation by tint not lines.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Notion — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Newsreader:opsz,wght@6..72,600&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Inter", system-ui, sans-serif; --serif:"Newsreader", Georgia, serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#FFFFFF; --card:#F7F6F3; --border:#E9E9E6; --accent:#2383E2;
  --accent-text:#155A9E;
  --fg:#37352F; --muted-fg:#6F6E6B;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-family:var(--serif);font-size:32px;line-height:1.15;margin:16px 0 8px;font-weight:600}
h2{font-family:var(--serif);font-size:24px;line-height:1.25;font-weight:600}
h3{font-size:18px;line-height:1.35;font-weight:600}
p{line-height:1.7}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.info-i{display:inline-flex;align-items:center;justify-content:center;width:18px;height:18px;border-radius:50%;border:1.5px solid var(--muted-fg);color:var(--muted-fg);font:700 12px/1 var(--sans);flex:none}
.callout{display:flex;gap:10px;align-items:flex-start;background:var(--card);
  border-radius:8px;padding:14px 16px;font-size:15px;line-height:1.6}
.todo{list-style:none;margin:0;padding:0;font-size:15px;line-height:1.7}
.todo li{padding:6px 0 6px 28px;position:relative}
.todo li::before{content:"";position:absolute;left:0;top:9px;width:16px;height:16px;
  border:1px solid var(--border);border-radius:3px;background:#fff}
.todo li.done{color:var(--muted-fg);text-decoration:line-through}
.todo li.done::before{background:var(--accent);border-color:var(--accent);content:"✓";color:#fff;font-size:11px;line-height:16px;text-align:center}
.slash{display:inline-block;padding:2px 8px;border-radius:4px;font:500 12px/1.6 var(--mono);
  background:#DCE9F7;color:var(--accent-text)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:8px;border:1px solid transparent;
  font:500 14px/1 var(--sans);cursor:pointer;box-shadow:none;
  background:var(--accent);color:#fff;transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border)}
.btn-outline:hover{background:var(--card)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:12px;padding:20px;box-shadow:none}
.badge{display:inline-flex;align-items:center;border-radius:6px;
  padding:2px 10px;font:500 12px/1.6 var(--sans);
  background:var(--card);color:var(--muted-fg);border:1px solid var(--border)}
.input{height:40px;width:100%;border-radius:8px;border:1px solid var(--border);
  background:#fff;padding:0 12px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 25%, transparent)}
.btn:active{opacity:.85}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.btn:disabled{opacity:.5;cursor:not-allowed}
.row{transition:background .1s ease-out}
.row:hover{background:var(--card)}
.row[aria-selected="true"]{background:var(--card)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:680px;margin:0 auto;padding:48px 24px">
    <span class="badge">Notion</span>
    <h1>Product Handbook</h1>
    <p class="muted">Workspace / Design Spec · Edited 2m ago</p>
    <div class="callout" style="margin-top:20px"><span class="info-i">i</span><span>Keep UI quiet so writing and thinking stay effortless.</span></div>
    <ul class="todo" style="margin-top:16px">
    <li class="done">Define warm stone neutral scale</li>
    <li>Draft Q4 launch checklist</li>
    <li>Sync team wiki &amp; templates</li>
    </ul>
    <div class="card" style="margin-top:16px"><span style="font-size:14px;color:var(--muted-fg)">Type / for blocks</span> <span class="slash" style="float:right">/callout</span></div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
Notion 文档极简风：纯白底 #FFFFFF，提示块用温润暖灰 #F7F6F3，文字用暖墨黑 #37352F；弱化硬边框，以宽松单栏留白与块级排版呈现。
规则：暖墨 #37352F 非纯黑，单栏 ≤680px、行距 1.7，衬线标题+无衬线正文；分隔靠色块留白、零投影，钴蓝只在链接/斜杠提示/焦点，hover 只变底色。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥36px; honor `prefers-reduced-motion`.
6. Check the page against the original image: [`assets/10-styles/04-notion.jpg`](assets/10-styles/04-notion.jpg).
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Signature moment (§4): borderless warm-stone callout + square-checkbox to-dos in a ≤680px column, no frame around the document.
9. States per §4 (tint-only hover, selected = warm-stone fill); Application share dialog (§7) separates by tint, not shadow.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Notion style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
