# Teenage Engineering — 工业硬件派

> **元数据** — 温度：大胆 · 适配媒介：硬件/音乐主题、产品面板式页面 · 纯 HTML 还原度：≈85%（DINish 换 Space Mono 等） · 中文排印：全大写等宽只管英文刻注标签；中文正文别整段等宽，橙底文字保持近黑

> Standalone style in the [html-styles](README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference image: see `assets/10-styles/` (the style’s reference image, 1170×3780).

![Teenage Engineering — 工业硬件 · 等宽字体](assets/10-styles/06-teenage-engineering.jpg)

## 1. The "Teenage Engineering" look, in a few sentences

把合成器旋钮与阳极铝面板搬上屏幕，极客感拉满。阳极暖灰底，哑光铝壳卡片，机械刻线分割；内嵌一块深黑 OLED 小屏，波形用橙色折线画在上面。圆旋钮与实体方键是触感来源；全站等宽刻注字，全部大写。

```text
Feels:  a synth panel you can touch; anodized aluminium, engraved mono labels, one industrial orange; playful but precise.
Rules:
        - Ground `#ECECE8`, shell `#DFDFD9`, engraved lines `#B5B5AC`; the only dark surface is the black OLED inset.
        - All type is mono, labels uppercase: display 28px/700 caps, caption 11px caps; sentence-case body is the 1 exception ≈.
        - Orange `#FF4F00` is functional only — REC, waveform, active indicator; text on orange is near-black `#1A1A18`, never white.
        - Controls are physical: round knobs with a coloured index dot, square keys 4px radius white with 1px grey edge.
        - Cards radius 12px with inset top highlight + `0 4px 12px` soft shadow — machined, not floating.
        - Press travels 2px down with an inset shadow in 80ms ≈; motion is mechanical steps, never ease-out float.
Swaps:  DINish → Space Mono / DIN Alternate / system mono (see §3).
Avoid:  sentence-case UI chrome, white text on orange, glass/blur, soft pastel, radius above 12px, decorative illustration instead of controls.
```

Use it for: music / hardware products, playful synth or gadget pages, spec sheets.
Do **not** use it as-is for: formal docs, finance, or anything where all-caps mono and orange everywhere would hurt readability.

## 2. Color palette (exact tokens)

Primary theme — Light-first（原图主题）. These four tokens are exact:

| Token | Value | Role |
|---|---|---|
| `--bg` | `#ECECE8` | Page background — 阳极灰白 |
| `--card` | `#DFDFD9` | Card surface — 哑光铝壳 |
| `--border` | `#B5B5AC` | Borders — 机械刻线 |
| `--accent` | `#FF4F00` | Accent, single focal colour — 工业橙红 |
| `--fg` | `#1A1A18` | Body text |
| `--muted-fg` | `#5F5F58` | Secondary text |

Contrast, primary theme (WCAG): `--fg` on `--bg` 14.72:1, on `--card` 13.03:1; `--muted-fg` on `--bg` 5.43:1, on `--card` 4.81:1 — all ≥ 4.5:1 (AA for body text). `--muted-fg` was adjusted from `#6E6E66` to `#5F5F58` to reach AA (see ratios below).

Measured audit (extract-taste `measure.mjs image`, reference card): anodized cluster `#ebece7` 65.2%, shell cluster `#dfe0da` 14.9%, engraved-line cluster `#d3d3cd` 7.5% + `#b3b0aa` 4.7%, OLED/ink cluster `#1d1713` 5.3% — within JPEG tolerance of `#ECECE8` / `#DFDFD9` / `#B5B5AC`; orange `#FF4F00` is a small-share functional colour and does not form a top cluster. Tokens stand unchanged.

### Adapted opposite theme (labelled — NOT from the image)

The image gives one theme only (Light-first（原图主题）). The opposite theme below is an
adaptation for pages that need both themes: same accent, neutrals swapped to the
matching light/dark ramp. Do not cite these values as the image's palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#1A1A18` | Page background (adapted) |
| `--card` | `#262622` | Card surface (adapted) |
| `--border` | `#4A4A44` | Borders (adapted) |
| `--accent` | `#FF4F00` | Accent — unchanged |
| `--fg` | `#ECECE8` | Body text (adapted) |
| `--muted-fg` | `#A8A8A0` | Secondary text (adapted) |

## 3. Typography

- **Fonts: DINish + Space Mono** (`SPACE MONO · ANODIZED · TACTILE · OP-1 GRID`).
- Body / headings: `"Space Mono", "DINish", "DIN Alternate", ui-monospace, monospace`; numbers, timestamps and labels: `"Space Mono", "DINish", ui-monospace, monospace`.
- Scale: Display 28px/1.2/700 (Space Mono, all caps) · Title 20px/1.3/700 · Heading 16px/1.4/700 · Body 14px/1.6/400 (mono) · Caption 11px/1.4/400 (mono, all caps)
- All type is mono, labels all caps — that is the hardware-panel language. Sizes are a starter default.
- Headings slightly negative letter-spacing (`-0.02em`); small uppercase labels get positive spacing; numbers are tabular / monospace where the image shows them.
- Note: DINish is a commercial font; Space Mono (Google Fonts) carries the mono roles in the starter, DIN Alternate / system mono is the fallback.

## 4. Signature details

OLED 小屏：纯黑底（`#000`）、8px 圆角，里面是橙色阶梯波形（SVG `polyline`，`stroke: var(--accent)`）。旋钮：圆形，灰底 + 彩色圆点指示（橙/黄/蓝/灰四色对应 FREQ / MOD / ENV / MIX）。方键：白底方块、1px 灰边、4px 圆角，等宽大写标签；REC 键通体橙红白字。

**Signature moment — the OLED strip between two knobs.** A machined `#DFDFD9` panel (12px radius, inset top highlight) holding a pure-black OLED window (8px radius) where an orange stepped waveform is drawn as an SVG polyline — square steps, 2px stroke, no fill, no glow. Flanking it, round knobs: grey discs with a single coloured index dot (orange/yellow/blue/grey for FREQ/MOD/ENV/MIX) and an engraved mono caption under each. Below, a row of white square keys with uppercase mono labels, the REC key solid orange with near-black text. Draw the waveform and knobs in SVG/CSS; a photo or a smooth sine curve breaks it.

**States & motion.** Hover: key face brightens to white, knob dot unchanged (no glow). Press: key `translateY(2px)` + inset shadow `inset 0 2px 4px rgba(0,0,0,.18)` ≈80ms linear — travel, not fade. Focus-visible: 2px orange outline, 2px offset. Selected/active key: orange index dot or solid orange face (REC pattern), label stays near-black. Disabled: face drops to shell `#DFDFD9`, label muted `#5F5F58`, no travel. Knob turn rotates the dot in 15° detents ≈; waveform steps, never tweens smoothly. Reduced-motion: no travel, state shown by face colour alone.

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Space Mono", "DINish", "DIN Alternate", ui-monospace, monospace; --mono:"Space Mono", "DINish", "DIN Alternate", ui-monospace, monospace;
  --bg:#ECECE8; --card:#DFDFD9; --border:#B5B5AC; --accent:#FF4F00;
  --fg:#1A1A18; --muted-fg:#5F5F58;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--mono);-webkit-font-smoothing:antialiased}
h1{font-size:28px;line-height:1.2;letter-spacing:0;margin:16px 0 8px;font-weight:700;text-transform:uppercase}
h2{font-size:20px;line-height:1.3;font-weight:700;text-transform:uppercase}
h3{font-size:16px;line-height:1.4;font-weight:700;text-transform:uppercase}
p{font-size:14px;line-height:1.6}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.caps{text-transform:uppercase;letter-spacing:.06em}
.oled{background:#000000;border-radius:8px;padding:12px}
.knob{width:48px;height:48px;border-radius:50%;display:inline-block;position:relative;
  background:radial-gradient(circle at 35% 30%, #fff, #DFDFD9);
  border:1px solid var(--border);box-shadow:0 2px 4px rgba(0,0,0,.15)}
.knob::after{content:"";position:absolute;top:6px;left:50%;width:8px;height:8px;margin-left:-4px;
  border-radius:50%;background:var(--accent)}
.key{height:40px;border-radius:4px;border:1px solid var(--border);background:#fff;color:var(--fg);
  font:700 13px/1 var(--mono);cursor:pointer}
.key.rec{background:var(--accent);border-color:var(--accent);color:#1A1A18}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:40px;padding:0 16px;border-radius:8px;border:1px solid transparent;
  font:700 13px/1 var(--mono);text-transform:uppercase;cursor:pointer;
  background:var(--accent);color:#1A1A18;box-shadow:0 2px 0 rgba(0,0,0,.12);transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:#fff;color:var(--fg);border-color:var(--border);box-shadow:none}
.btn-outline:hover{background:var(--card)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:12px;padding:20px;
  box-shadow:inset 0 1px 0 rgba(255,255,255,.5), 0 4px 12px rgba(0,0,0,.08)}
.badge{display:inline-flex;align-items:center;border-radius:4px;
  padding:2px 10px;font:700 11px/1.6 var(--mono);letter-spacing:.06em;text-transform:uppercase;
  background:#fff;color:var(--fg);border:1px solid var(--border)}
.input{height:40px;width:100%;border-radius:4px;border:1px solid var(--border);
  background:#fff;padding:0 12px;font:400 14px/1 var(--mono);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
.btn{transition:opacity .2s,transform .08s linear,box-shadow .08s linear}
.btn:active{transform:translateY(2px);box-shadow:inset 0 2px 4px rgba(0,0,0,.18)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.btn:disabled{background:var(--card);color:var(--muted-fg);cursor:not-allowed}
.key[aria-pressed="true"]{box-shadow:inset 0 2px 4px rgba(0,0,0,.18)}
```

- **Button:** `.btn` — orange fill `#FF4F00`, near-black text `#1A1A18`, 8px radius, mono all-caps; `.key` is the square hardware key (4px radius, white, `.rec` is solid orange with near-black text). White text on orange is 3.30:1 and fails AA — the near-black text (5.29:1) is the accessible choice.
- **Card:** `.card` — anodized `#DFDFD9` fill, 1px `#B5B5AC` border, 12px radius, inset top highlight + soft `0 4px 12px` shadow; `.oled` is the black screen (§4).
- **Badge:** `.badge` — white, mono all-caps, 4px radius, 1px border.
- **Input:** `.input` — 40px, white fill, 4px radius, mono text; focus ring is the accent at 30%.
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

### Application — preset empty state (not in the reference)

A 560px-max shell card (`#DFDFD9`, 12px radius, inset highlight): black OLED strip 64px high showing a flat orange line at mid-height with mono caption `NO PRESET — 00`; below, 4 white square keys labelled `SAVE / LOAD / INIT / REC` (REC solid orange, near-black text) and one knob with grey index dot. No illustration, no friendly copy beyond the engraved labels. Check: all-mono uppercase, orange functional only, keys travel on press.

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Teenage Engineering — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Space Mono", "DINish", "DIN Alternate", ui-monospace, monospace; --mono:"Space Mono", "DINish", "DIN Alternate", ui-monospace, monospace;
  --bg:#ECECE8; --card:#DFDFD9; --border:#B5B5AC; --accent:#FF4F00;
  --fg:#1A1A18; --muted-fg:#5F5F58;
}
body{margin:0;background:var(--bg);color:var(--fg);
  font-family:var(--mono);-webkit-font-smoothing:antialiased}
h1{font-size:28px;line-height:1.2;letter-spacing:0;margin:16px 0 8px;font-weight:700;text-transform:uppercase}
h2{font-size:20px;line-height:1.3;font-weight:700;text-transform:uppercase}
h3{font-size:16px;line-height:1.4;font-weight:700;text-transform:uppercase}
p{font-size:14px;line-height:1.6}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.caps{text-transform:uppercase;letter-spacing:.06em}
.oled{background:#000000;border-radius:8px;padding:12px}
.knob{width:48px;height:48px;border-radius:50%;display:inline-block;position:relative;
  background:radial-gradient(circle at 35% 30%, #fff, #DFDFD9);
  border:1px solid var(--border);box-shadow:0 2px 4px rgba(0,0,0,.15)}
.knob::after{content:"";position:absolute;top:6px;left:50%;width:8px;height:8px;margin-left:-4px;
  border-radius:50%;background:var(--accent)}
.key{height:40px;border-radius:4px;border:1px solid var(--border);background:#fff;color:var(--fg);
  font:700 13px/1 var(--mono);cursor:pointer}
.key.rec{background:var(--accent);border-color:var(--accent);color:#1A1A18}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:40px;padding:0 16px;border-radius:8px;border:1px solid transparent;
  font:700 13px/1 var(--mono);text-transform:uppercase;cursor:pointer;
  background:var(--accent);color:#1A1A18;box-shadow:0 2px 0 rgba(0,0,0,.12);transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:#fff;color:var(--fg);border-color:var(--border);box-shadow:none}
.btn-outline:hover{background:var(--card)}
.card{background:var(--card);color:var(--fg);
  border:1px solid var(--border);border-radius:12px;padding:20px;
  box-shadow:inset 0 1px 0 rgba(255,255,255,.5), 0 4px 12px rgba(0,0,0,.08)}
.badge{display:inline-flex;align-items:center;border-radius:4px;
  padding:2px 10px;font:700 11px/1.6 var(--mono);letter-spacing:.06em;text-transform:uppercase;
  background:#fff;color:var(--fg);border:1px solid var(--border)}
.input{height:40px;width:100%;border-radius:4px;border:1px solid var(--border);
  background:#fff;padding:0 12px;font:400 14px/1 var(--mono);color:var(--fg);box-shadow:none}
.input::placeholder{color:var(--muted-fg)}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
.btn{transition:opacity .2s,transform .08s linear,box-shadow .08s linear}
.btn:active{transform:translateY(2px);box-shadow:inset 0 2px 4px rgba(0,0,0,.18)}
.btn:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.btn:disabled{background:var(--card);color:var(--muted-fg);cursor:not-allowed}
.key[aria-pressed="true"]{box-shadow:inset 0 2px 4px rgba(0,0,0,.18)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:680px;margin:0 auto;padding:48px 24px">
    <span class="badge">Teenage Engineering</span>
    <h1>Industrial hardware, mono type.</h1>
    <p class="muted caps">Synth · Pulse · 128 BPM — 把合成器旋钮与阳极铝面板搬上屏幕。</p>
    <div class="card" style="margin-top:24px">
    <div class="oled"><p class="mono" style="margin:0 0 8px;font-size:12px;color:#FF4F00">SYNTH · PULSE <span style="float:right;color:#fff">128 BPM</span></p><svg viewBox="0 0 300 40" width="100%" height="40"><polyline points="0,20 40,20 40,8 80,8 80,32 120,32 120,12 160,12 160,28 200,28 200,8 240,8 240,20 300,20" fill="none" stroke="#FF4F00" stroke-width="2"/></svg></div>
    <div style="display:flex;gap:16px;justify-content:space-around;margin-top:20px"><span class="knob"></span><span class="knob" style="--accent:#F5B800"></span><span class="knob" style="--accent:#6B8EBF"></span><span class="knob" style="--accent:#8A8A80"></span></div>
    <div style="display:grid;grid-template-columns:repeat(5,1fr);gap:8px;margin-top:20px"><button class="key">01</button><button class="key">02</button><button class="key">03</button><button class="key">04</button><button class="key rec">REC</button></div>
    </div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim core + extract-taste rules)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
Teenage Engineering 硬件风：阳极暖灰 #ECECE8 配内嵌深黑 OLED 小屏、圆旋钮与实体方键；全站等宽刻注字，仅以工业橙 #FF4F00 做功能高亮。
规则：全站等宽大写刻注，橙只做功能色且橙上用近黑字；OLED 黑屏+橙色阶梯波形、圆旋钮彩点、方键 4px；按压下沉 2px 机械行程 80ms。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥36px; honor `prefers-reduced-motion`.
6. Check the page against the original image: [`assets/10-styles/06-teenage-engineering.jpg`](assets/10-styles/06-teenage-engineering.jpg).
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
8. Signature moment (§4): black OLED + stepped orange waveform (SVG, no glow) flanked by dotted knobs, REC key pattern.
9. States per §4 (2px key travel, orange focus outline, pressed inset); Application empty state (§7) stays engraved-mono.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Teenage Engineering style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
