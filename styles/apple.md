# Apple — 光感留白派

> **元数据** — 温度：安静 · 适配媒介：产品页、讲解页 hero、Bento 式概览 · 纯 HTML 还原度：≈95%（SF Pro 换 system/Inter 后） · 中文排印：中文大标题别套 -0.02em 负字距，行高放宽到 1.6；胶囊按钮中文内边距加宽

> Standalone style in the [OhMyHtml](../README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference image: see `assets/10-styles/` (the style’s reference image, 1170×3780).

![Apple — 大留白 · 柔和弥散](assets/10-styles/05-apple.jpg)

## 1. The "Apple" look, in a few sentences

画廊级呼吸留白配合大圆角柔光，让界面像精致器物。画廊浅灰底，纯白 Bento 卡片用 20px 大圆角与柔和弥散影悬浮其上；标题是 SF Pro 紧字距大标题，克制中灰；按钮是全圆胶囊，苹果智蓝只出现在主按钮和开关上。

```text
Feels:  a gallery wall; huge tight type, soft light, objects floating on air; restraint as luxury.
Rules:
        - Gallery ground `#F5F5F7`, white Bento cards radius 20px (small 18px), 12px gaps; border `#E5E5EA` is barely there.
        - One shadow only: `0 12px 32px rgba(0,0,0,.06)` diffuse — if you can see its edge, it is too strong.
        - Display type 44px/1.05/700 at `-0.02em` ≈, body 17px/1.5, ink `#1D1D1F`, muted `#6E6E73`; whitespace ≥ type size around heroes.
        - Buttons are full pills (9999px) with a 44px hit area; accent `#0071E3` only on the primary pill, links and switches; colour never carries meaning alone.
        - The pastel wash is a radial gradient at ≤8% opacity behind 1 hero area — light on a wall, not a coloured background.
        - Hover brightens/lifts 2px ≈300ms with a soft ease; press is `scale(.97)` — springy, never snappy.
Swaps:  SF Pro → system stack / Inter outside Apple devices (see §3).
Avoid:  small radii on cards, hard borders, dense tables, grey-black shadows with visible edges, more than 1 accent hue, cramped heroes, hit areas under 44px, glass on the content layer, nested modals, Thin/Ultralight UI text.
```

Use it for: product pages, galleries, feature showcases, Bento-style marketing.
Do **not** use it as-is for: dense data tables, code-heavy tools, or anything needing small radii and hard edges.

## 2. Color palette (exact tokens)

Primary theme — Light-first（原图主题）. These four tokens are exact:

| Token | Value | Role |
|---|---|---|
| `--bg` | `#F5F5F7` | Page background — 画廊浅灰 |
| `--card` | `#FFFFFF` | Card surface — 柔光纯白 |
| `--border` | `#E5E5EA` | Borders — 雾面细边 |
| `--accent` | `#0071E3` | Accent, single focal colour — 苹果智蓝 |
| `--fg` | `#1D1D1F` | Body text |
| `--muted-fg` | `#6E6E73` | Secondary text |

Contrast, primary theme (WCAG): `--fg` on `--bg` 15.46:1, on `--card` 16.83:1; `--muted-fg` on `--bg` 4.66:1, on `--card` 5.07:1 — all ≥ 4.5:1 (AA for body text). `--muted-fg` was adjusted from `#86868B` to `#6E6E73` to reach AA (see ratios below).

Measured audit (extract-taste `measure.mjs image`, reference card): gallery cluster `#f6f6f8` 81.5%, border cluster `#e7e8ec` 8.9%, muted cluster `#d5d7db` 5.8% — within JPEG tolerance of `#F5F5F7` / `#E5E5EA`; the blue cluster `#447097` 1.4% is the accent `#0071E3` averaged with white card area. Tokens stand unchanged.

### Semantic colour roles (principles adapted from Apple HIG)

Name colour by role, not by value; components reference roles so light/dark and
contrast settings remap in one place. Do not hard-code platform system colour
values — the hexes below are this style's own tokens filling each role.

| Role | Light | Dark (adapted) | Use |
|---|---|---|---|
| `label` (`--fg`) | `#1D1D1F` | `#F5F5F7` | Primary text |
| `secondaryLabel` (`--muted-fg`) | `#6E6E73` | `#98989D` | Secondary text (≥4.5:1 body) |
| `tertiaryLabel` (`--tertiary-fg`) | `#8E8E93` | `#636366` | Large text / placeholders only, never body |
| `background` (`--bg`) | `#F5F5F7` | `#000000` | Page ground |
| `secondaryBackground` (`--card`) | `#FFFFFF` | `#1C1C1E` | Grouped content surface |
| `separator` (`--border`) | `#E5E5EA` | `#38383A` | Hairlines between rows/groups |
| `tint` (`--accent`) | `#0071E3` | `#0071E3` | Interactive / primary action only |

Colour never carries meaning alone: state also gets a label, icon shape, position
or weight change (a green switch still reads as on/off by knob position).

### Adapted opposite theme (labelled — NOT from the image)

The image gives one theme only (Light-first（原图主题）). The opposite theme below is an
adaptation for pages that need both themes: same accent, neutrals swapped to the
matching light/dark ramp. Do not cite these values as the image's palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#000000` | Page background (adapted) |
| `--card` | `#1C1C1E` | Card surface (adapted) |
| `--border` | `#38383A` | Borders (adapted) |
| `--accent` | `#0071E3` | Accent — unchanged |
| `--fg` | `#F5F5F7` | Body text (adapted) |
| `--muted-fg` | `#98989D` | Secondary text (adapted) |

## 3. Typography

- **Fonts: SF Pro Display** (`SF PRO · SQUIRCLE · SOFT BLUR · GALLERY`).
- Body / headings: `-apple-system, "SF Pro Display", "Inter", system-ui, sans-serif`; numbers, timestamps and labels: `ui-monospace, SFMono-Regular, Menlo, monospace`.
- Scale (rem, 16px root): Display 2.75rem/1.05/700 · Title 1.75rem/1.15/700 · Heading 1.25rem/1.25/600 · Body 1.0625rem/1.5/400 · Caption 0.8125rem/1.4/400
- Large, tight display type with big whitespace around it. Sizes are a starter default; the reference gives SF Pro + tight tracking.
- Headings slightly negative letter-spacing (`-0.02em`); small uppercase labels get positive spacing; numbers are tabular / monospace where the image shows them.
- Type scaling (Dynamic Type analogue): size text in `rem`, never lock containers to fixed heights; at 200% zoom / larger root font the layout reflows and wraps — no truncation of labels or button text. Hierarchy comes from size + weight + secondary colour together; never Thin/Ultralight weights for UI text.
- Note: SF Pro is an Apple system font; outside Apple devices the stack falls back to Inter / system-ui, which is the intended behaviour.

## 4. Signature details

Bento 网格：2 列卡片拼成一块大面板，卡片之间 12px 间距，圆角 20px（小卡 18px）。阴影是极柔的弥散影：`0 12px 32px rgba(0,0,0,.06)`，无硬边。背景可加一层极淡的粉蓝渐变晕染（`radial-gradient`，透明度 ≤0.08），像光落在墙面上。开关是绿色椭圆（True Tone 式），主按钮是全圆胶囊。

**Signature moment — the Bento wall under a giant headline.** A 44px tight-tracked headline with gallery air around it (margins at least the cap-height, usually 2×), then a 2-column Bento of white 20px-radius cards, 12px apart, each floating on the single diffuse shadow, one card carrying the product visual large and cropped by the card edge. A faint pink-blue radial wash (≤8%) sits behind the whole block like light on the gallery wall. The recognisable stack is: air first, type second, Bento third — shrink the whitespace and it becomes a generic SaaS grid.

**States & motion.** Hover: pill brightens (`filter:brightness(1.06)` ≈), card lifts `translateY(-2px)` with shadow to `0 16px 40px rgba(0,0,0,.08)`, 300ms `cubic-bezier(.2,.8,.2,1)` ≈. Press: `scale(.97)`. Focus-visible: 2px accent outline, 3px offset (inputs keep the 30%-accent ring). Switch on: green track (the one allowed second colour, state-only), knob slides 20px in 250ms ≈. Selected segmented item: white pill + soft shadow on `#F5F5F7` track. Disabled: `opacity:.4`, no lift. Motion is slow and soft; nothing under 200ms except press.

**Material layers.** Two layers only. Content layer: solid `secondaryBackground` cards on `background` — no glass, no blur under body text. Functional layer: navigation bars, toolbars and floating controls may use a translucent material (`.chrome` in §5: card colour at ~72% + `backdrop-filter: blur(20px) saturate(180%)`, hairline separator below) so content scrolls visibly beneath chrome. Under `prefers-reduced-transparency: reduce` the material becomes solid; under `prefers-contrast: more` separators and control borders strengthen toward `label`. Body text on material must still measure ≥4.5:1 at the brightest area behind it — if it cannot, the surface goes solid. Floating glass beyond chrome (dialogs, docks, toasts) follows the liquid-glass material rules: asymmetric specular rim, adaptive tint, optional Chromium-only refraction with blur fallback.

**Feedback & modality.** Feedback is in place first (state change, inline message beside the control); confirm only destructive or irreversible actions. A sheet is for one self-contained task: clear title, explicit Done/Cancel, confirm before discarding unsaved changes. Alerts are only for critical decisions that block everything else. Never nest a modal inside a modal. One primary navigation structure per page (tabs navigate, they never execute actions); one solid primary action per view.

Principles in this section adapted from [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/); paraphrased, no Apple assets or endorsement implied. Review lens: purpose, agency, responsibility, familiarity, flexibility, simplicity, craft, delight — one question each in `review/README.md` redesign audit.

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:-apple-system, "SF Pro Display", "Inter", system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#F5F5F7; --card:#FFFFFF; --border:#E5E5EA; --accent:#0071E3;
  --fg:#1D1D1F; --muted-fg:#6E6E73; --tertiary-fg:#8E8E93;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:2.75rem;line-height:1.05;letter-spacing:-.02em;margin:16px 0 8px;font-weight:700}
h2{font-size:1.75rem;line-height:1.15;font-weight:700}
h3{font-size:1.25rem;line-height:1.25;font-weight:600}
p{font-size:1.0625rem;line-height:1.5}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.bento{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  min-height:44px;padding:10px 22px;border-radius:9999px;border:1px solid transparent;
  font:500 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:#fff;box-shadow:none;transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:#fff;color:var(--accent);border-color:var(--border)}
.btn-outline:hover{background:var(--bg)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:20px;padding:24px;
  box-shadow:0 12px 32px rgba(0,0,0,.06)}
.bento .card{border-radius:20px}
.switch{width:44px;height:26px;border-radius:9999px;background:#34C759;position:relative;display:inline-block;cursor:pointer}
.switch::before{content:"";position:absolute;inset:-9px 0}
.switch::after{content:"";position:absolute;top:3px;right:3px;width:20px;height:20px;border-radius:50%;background:#fff;box-shadow:0 1px 3px rgba(0,0,0,.2)}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:500 12px/1.6 var(--sans);
  background:#fff;color:var(--muted-fg);border:1px solid var(--border)}
.input{min-height:44px;width:100%;border-radius:12px;border:1px solid var(--border);
  background:#fff;padding:0 12px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
.btn{transition:opacity .2s,transform .25s cubic-bezier(.2,.8,.2,1),filter .2s}
.btn:hover{filter:brightness(1.06)}
.btn:active{transform:scale(.97)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.card{transition:transform .3s cubic-bezier(.2,.8,.2,1),box-shadow .3s cubic-bezier(.2,.8,.2,1)}
.card:hover{transform:translateY(-2px);box-shadow:0 16px 40px rgba(0,0,0,.08)}
.chrome{position:sticky;top:0;z-index:10;padding:12px 24px;
  background:color-mix(in srgb, var(--card) 72%, transparent);
  -webkit-backdrop-filter:blur(20px) saturate(180%);backdrop-filter:blur(20px) saturate(180%);
  border-bottom:1px solid var(--border)}
@media (prefers-reduced-transparency: reduce){
  .chrome{background:var(--card);-webkit-backdrop-filter:none;backdrop-filter:none}
}
@media (prefers-contrast: more){
  .chrome,.card,.input,.btn-outline{border-color:var(--fg)}
}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
```

- **Button:** `.btn` — accent fill `#0071E3`, white text, **pill (9999px)**, 44px hit area (visual may be smaller only if padding keeps the hit area ≥44×44px, adjacent targets ≥8px apart); `.btn-outline` — white fill, accent text.
- **Card:** `.card` — white fill, 20px radius, **one** soft diffuse shadow `0 12px 32px rgba(0,0,0,.06)`; Bento grid is 2 columns, 12px gap (§4).
- **Badge:** `.badge` — white pill, muted text, 1px `#E5E5EA` border.
- **Input:** `.input` — min-height 44px, white fill, 12px radius; focus ring is the accent at 30%.
- **Chrome:** `.chrome` — functional-layer material for nav/toolbars only (§4); content cards stay solid. Switch visual is 44×26px with a 44×44px hit area via `::before`.
## 6. Dark / light handling

- Theme switch is a `.dark` class on `<html>` (default: system preference). Tokens are defined twice — `:root` for the primary theme in §2 and `.dark` (or `:root` swapped) for the adapted opposite theme. Components only ever reference the semantic `--bg` / `--card` / `--border` / `--accent` / `--fg` / `--muted-fg` variables, never a hardcoded hex.
- The adapted theme in §2 is labelled as adapted: same accent, neutrals swapped. Check contrast in both themes before shipping — the accent on the adapted background must still pass for text-sized use; if it does not, darken/lighten the accent only for that theme and note it in the page, never silently change the primary tokens.
- Honor `prefers-reduced-motion` (collapse durations to `0.01ms`), `prefers-reduced-transparency` (material → solid) and `prefers-contrast: more` (stronger borders); all three are in the §5/§8 CSS.

## 7. Do / Don't

**Do**
- Start from the §2 token block, never from a default palette.
- Use the accent sparingly — one focal colour, one primary action per view.
- Keep the signature detail from §4 visible in every page (it is what makes this style recognisable).
- Test both themes; hit targets ≥44×44px with ≥8px between adjacent targets; focus ring on every interactive element.
- Name colour by semantic role (§2); pair every colour-coded state with label/shape/position.

**Don't**
- Don't add a second brand hue, a drop shadow the image forbids, or a radius the style forbids (see §4/§5).
- Don't use the accent for static body text.
- Don't stack the signature effect on every surface — one focal surface per view, the rest quiet.
- Don't put glass/blur on the content layer, nest modals, or use alerts for non-critical messages (§4).

### Application — settings sheet (not in the reference)

A 640px-max sheet of grouped white cards (20px radius, diffuse shadow, 12px gaps) on `#F5F5F7`: group title 13px muted uppercase ≈, rows 52px with 17px labels left and switches/chevrons right, hairline `#E5E5EA` separators inset 16px from the left; explicit Done/Cancel in the sheet header, confirm before discarding unsaved changes, one accent pill at the bottom only if there is a primary action. No mesh, no gradient inside groups. Check: air around groups, pill geometry, green only as switch state.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Apple — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:-apple-system, "SF Pro Display", "Inter", system-ui, sans-serif; --mono:ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#F5F5F7; --card:#FFFFFF; --border:#E5E5EA; --accent:#0071E3;
  --fg:#1D1D1F; --muted-fg:#6E6E73; --tertiary-fg:#8E8E93;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:2.75rem;line-height:1.05;letter-spacing:-.02em;margin:16px 0 8px;font-weight:700}
h2{font-size:1.75rem;line-height:1.15;font-weight:700}
h3{font-size:1.25rem;line-height:1.25;font-weight:600}
p{font-size:1.0625rem;line-height:1.5}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.bento{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  min-height:44px;padding:10px 22px;border-radius:9999px;border:1px solid transparent;
  font:500 15px/1 var(--sans);cursor:pointer;
  background:var(--accent);color:#fff;box-shadow:none;transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:#fff;color:var(--accent);border-color:var(--border)}
.btn-outline:hover{background:var(--bg)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:20px;padding:24px;
  box-shadow:0 12px 32px rgba(0,0,0,.06)}
.bento .card{border-radius:20px}
.switch{width:44px;height:26px;border-radius:9999px;background:#34C759;position:relative;display:inline-block;cursor:pointer}
.switch::before{content:"";position:absolute;inset:-9px 0}
.switch::after{content:"";position:absolute;top:3px;right:3px;width:20px;height:20px;border-radius:50%;background:#fff;box-shadow:0 1px 3px rgba(0,0,0,.2)}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:500 12px/1.6 var(--sans);
  background:#fff;color:var(--muted-fg);border:1px solid var(--border)}
.input{min-height:44px;width:100%;border-radius:12px;border:1px solid var(--border);
  background:#fff;padding:0 12px;font:400 15px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
.btn{transition:opacity .2s,transform .25s cubic-bezier(.2,.8,.2,1),filter .2s}
.btn:hover{filter:brightness(1.06)}
.btn:active{transform:scale(.97)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.card{transition:transform .3s cubic-bezier(.2,.8,.2,1),box-shadow .3s cubic-bezier(.2,.8,.2,1)}
.card:hover{transform:translateY(-2px);box-shadow:0 16px 40px rgba(0,0,0,.08)}
.chrome{position:sticky;top:0;z-index:10;padding:12px 24px;
  background:color-mix(in srgb, var(--card) 72%, transparent);
  -webkit-backdrop-filter:blur(20px) saturate(180%);backdrop-filter:blur(20px) saturate(180%);
  border-bottom:1px solid var(--border)}
@media (prefers-reduced-transparency: reduce){
  .chrome{background:var(--card);-webkit-backdrop-filter:none;backdrop-filter:none}
}
@media (prefers-contrast: more){
  .chrome,.card,.input,.btn-outline{border-color:var(--fg)}
}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:680px;margin:0 auto;padding:48px 24px">
    <span class="badge">Apple</span>
    <h1 style="font-size:2.75rem">大留白，柔和弥散。</h1>
    <p class="muted">画廊级呼吸留白配合大圆角柔光，让界面像精致器物；主按钮是全圆胶囊。</p>
    <div class="bento" style="margin-top:28px">
    <div class="card"><p class="muted" style="margin:0;font-size:13px">ProMotion</p><p style="margin:4px 0;font-size:32px;font-weight:700">120<span style="font-size:15px;font-weight:500">Hz</span></p><p class="muted" style="margin:0;font-size:13px">Adaptive refresh</p></div>
    <div class="card"><p class="muted" style="margin:0 0 8px;font-size:13px">True Tone</p><span class="switch"></span><p class="muted" style="margin:8px 0 0;font-size:13px">Ambient match</p></div>
    </div>
    <div class="card" style="margin-top:12px;display:flex;align-items:center;justify-content:space-between"><span><span class="muted" style="font-size:13px">Studio Display</span><br><strong>5K Retina · 600 nits</strong></span><button class="btn">Learn more</button></div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
Apple 空间留白风：画廊浅灰 #F5F5F7 底 + 20px 大圆角纯白 Bento 卡片柔和弥散影；SF Pro 紧字距大标题，全圆胶囊按钮 #0071E3。
规则：留白先于内容，Bento 卡 20px 圆角+唯一柔影 0 12px 32px rgba(0,0,0,.06)；按钮全圆胶囊、命中区 ≥44px，智蓝只在主按钮/开关且颜色不单独表意；语义色角色命名（label/secondary/background/separator/tint）；毛玻璃材质只在导航/工具栏功能层，内容层实色，Reduce Transparency 时变实；就地反馈、破坏性才确认、sheet 自包含带 Done/Cancel、不嵌套 modal；字号 rem、200% 缩放重排不截断；动效慢而软 300ms，按压 scale(.97)。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥44×44px, adjacent targets ≥8px apart; honor `prefers-reduced-motion`, `prefers-reduced-transparency`, `prefers-contrast`.
6. Check the page against the original image: [`assets/10-styles/05-apple.jpg`](assets/10-styles/05-apple.jpg).
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Signature moment (§4): hero air ≥ cap-height, 2-col Bento 20px/12px, pastel wash ≤8% behind 1 area only.
9. States per §4 (soft lift, scale(.97) press, green switch state-only); Application settings sheet (§7) keeps grouped-card geometry.
10. Semantic roles (§2) used everywhere; colour never the sole carrier of meaning.
11. Material only on the functional layer (§4); content solid; body text on material ≥4.5:1 or it goes solid.
12. Modality discipline (§4): in-place feedback, destructive-only confirm, sheet Done/Cancel, no nested modal, one primary nav.
13. Type in rem; 200% zoom reflows without truncation; no Thin/Ultralight UI text.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Apple style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
