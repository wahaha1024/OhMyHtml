# Raycast — 效率毛玻璃派

> Standalone style in the [html-styles](README.md) repository. Self-contained — use it on its own, or mix it with another style. One file, own tokens, own components, own starter template; no dependency on any other style file.

Reference image: see `assets/10-styles/` (the style’s reference image, 1170×3780).

![Raycast — 效率工具 · 暗色毛玻璃](assets/10-styles/07-raycast.jpg)

## 1. The "Raycast" look, in a few sentences

暗色半透毛玻璃悬浮在微红氛围光上，天生为键盘而生。深炭底幕垫一层珊瑚红微光，主浮层是暗色半透玻璃：`backdrop-blur` + 1px 顶内高光。列表聚焦行提亮，底部一条快捷键条；所有操作都有一组按键标注。

Use it for: launchers, command palettes, productivity tools, keyboard-first apps.
Do **not** use it as-is for: long reading pages, marketing landing pages, or anything without a keyboard-first workflow.

## 2. Color palette (exact tokens)

Primary theme — Dark-first（原图主题）. These four tokens are exact:

| Token | Value | Role |
|---|---|---|
| `--bg` | `#111113` | Page background — 深炭底幕 |
| `--card` | `#1C1C22` | Card surface — 暗毛玻璃 |
| `--border` | `#2E2E38` | Borders — 玻璃高光 |
| `--accent` | `#FF6363` | Accent, single focal colour — 射线珊瑚 |
| `--fg` | `#F4F4F5` | Body text |
| `--muted-fg` | `#9A9BA0` | Secondary text |

Contrast, primary theme (WCAG): `--fg` on `--bg` 17.16:1, on `--card` 15.43:1; `--muted-fg` on `--bg` 6.80:1, on `--card` 6.11:1 — all ≥ 4.5:1 (AA for body text).

### Adapted opposite theme (labelled — NOT from the image)

The image gives one theme only (Dark-first（原图主题）). The opposite theme below is an
adaptation for pages that need both themes: same accent, neutrals swapped to the
matching light/dark ramp. Do not cite these values as the image's palette.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#F5F5F7` | Page background (adapted) |
| `--card` | `#FFFFFF` | Card surface (adapted) |
| `--border` | `#E5E5EA` | Borders (adapted) |
| `--accent` | `#FF6363` | Accent — unchanged |
| `--fg` | `#111113` | Body text (adapted) |
| `--muted-fg` | `#6B6B70` | Secondary text (adapted) |

## 3. Typography

- **Fonts: Inter + Geist Mono** (`INTER · DARK GLASS · CMD PALETTE · CORAL GLOW`).
- Body / headings: `"Inter", system-ui, sans-serif`; numbers, timestamps and labels: `"Geist Mono", ui-monospace, SFMono-Regular, Menlo, monospace`.
- Scale: Display 32px/1.1/700 · Title 20px/1.3/600 · Heading 16px/1.4/600 · Body 15px/1.55/400 · Caption 12px/1.4/400 (mono)
- Command-palette UI: compact rows, mono for shortcuts/timestamps. Sizes are a starter default.
- Headings slightly negative letter-spacing (`-0.02em`); small uppercase labels get positive spacing; numbers are tabular / monospace where the image shows them.
- Note: Geist Mono is not on Google Fonts; the starter loads Inter and falls back to the system mono stack. If Geist is available locally, put it first in `--mono`.

## 4. Signature details

命令面板：圆角 12px 的玻璃浮层（`background: rgba(28,28,34,.85); backdrop-filter: blur(16px) saturate(1.4)`），顶部搜索行 + 列表 + 底部快捷键条。氛围光：面板背后一团珊瑚红径向渐变（`radial-gradient(400px 200px at 50% 0%, rgba(255,99,99,.18), transparent)`）。列表行左侧是小彩色图标方块（⚡/⌘/◉），右侧是灰色分类词（Command / System / Extension）。

## 5. Core components (concrete CSS)
Base layer (shared by every component in this file):

```css
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Inter", system-ui, sans-serif; --mono:"Geist Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#111113; --card:#1C1C22; --border:#2E2E38; --accent:#FF6363;
  --fg:#F4F4F5; --muted-fg:#9A9BA0;
}
body{margin:0;background-color:var(--bg);color:var(--fg);
  background-image:radial-gradient(600px 300px at 50% 0%, rgba(255,99,99,.14), transparent 70%);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:32px;line-height:1.1;letter-spacing:-.02em;margin:16px 0 8px;font-weight:700}
h2{font-size:20px;line-height:1.3;font-weight:600}
h3{font-size:16px;line-height:1.4;font-weight:600}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.glow{background:radial-gradient(400px 200px at 50% 0%, rgba(255,99,99,.18), transparent);border-radius:16px}
.palette,.card{background:rgba(28,28,34,.85);
  -webkit-backdrop-filter:blur(16px) saturate(1.4);
  backdrop-filter:blur(16px) saturate(1.4);
  border:1px solid rgba(255,255,255,.12);border-radius:12px;
  box-shadow:0 24px 64px rgba(0,0,0,.5), inset 0 1px 0 rgba(255,255,255,.12)}
.card{padding:20px}
.row{display:flex;align-items:center;gap:10px;padding:8px 10px;border-radius:8px;
  font-size:14px;color:var(--fg)}
.row.active{background:rgba(255,255,255,.08)}
.row .ic{width:24px;height:24px;border-radius:6px;background:rgba(255,255,255,.08);display:inline-flex;align-items:center;justify-content:center;flex:none}
.row .tag{margin-left:auto;color:#C2C2C7;font:400 12px/1 var(--mono)}
kbd{font:500 12px/1 var(--mono);background:rgba(255,255,255,.08);border:1px solid var(--border);border-radius:4px;padding:3px 6px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:8px;border:1px solid transparent;
  font:500 14px/1 var(--sans);cursor:pointer;box-shadow:none;
  background:var(--accent);color:#fff;transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border)}
.btn-outline:hover{background:rgba(255,255,255,.06)}

.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:500 12px/1.6 var(--sans);
  background:rgba(255,99,99,.14);color:var(--accent);border:1px solid rgba(255,99,99,.3)}
.input{height:40px;width:100%;border-radius:8px;border:1px solid var(--border);
  background:rgba(255,255,255,.04);padding:0 12px;font:400 14px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:#C2C2C7}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
```

- **Button:** `.btn` — coral fill `#FF6363`, white text, 8px radius, **no shadow**; `.btn-outline` — transparent with a 1px glass border.
- **Card / palette:** `.palette` and `.card` — dark glass: `rgba(28,28,34,.85)` + `blur(16px) saturate(1.4)`, 12px radius, 1px top inner highlight, `0 24px 64px rgba(0,0,0,.5)` shadow; glass only works over a busy backdrop (§4, `.glow`).
- **Badge:** `.badge` — coral-tinted pill (14% accent fill, 30% accent border), coral text.
- **Input:** `.input` — 40px, translucent white fill (`rgba(255,255,255,.04)`), 8px radius; focus ring is the accent at 30%.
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

## 8. Standalone starter template (copy-paste)

A small demo page in this style alone. Save as `index.html` and open it.

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Raycast — Demo</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
:root{
  --sans:"Inter", system-ui, sans-serif; --mono:"Geist Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
  --bg:#111113; --card:#1C1C22; --border:#2E2E38; --accent:#FF6363;
  --fg:#F4F4F5; --muted-fg:#9A9BA0;
}
body{margin:0;background-color:var(--bg);color:var(--fg);
  background-image:radial-gradient(600px 300px at 50% 0%, rgba(255,99,99,.14), transparent 70%);
  font-family:var(--sans);-webkit-font-smoothing:antialiased}
h1{font-size:32px;line-height:1.1;letter-spacing:-.02em;margin:16px 0 8px;font-weight:700}
h2{font-size:20px;line-height:1.3;font-weight:600}
h3{font-size:16px;line-height:1.4;font-weight:600}
.muted{color:var(--muted-fg)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.glow{background:radial-gradient(400px 200px at 50% 0%, rgba(255,99,99,.18), transparent);border-radius:16px}
.palette,.card{background:rgba(28,28,34,.85);
  -webkit-backdrop-filter:blur(16px) saturate(1.4);
  backdrop-filter:blur(16px) saturate(1.4);
  border:1px solid rgba(255,255,255,.12);border-radius:12px;
  box-shadow:0 24px 64px rgba(0,0,0,.5), inset 0 1px 0 rgba(255,255,255,.12)}
.card{padding:20px}
.row{display:flex;align-items:center;gap:10px;padding:8px 10px;border-radius:8px;
  font-size:14px;color:var(--fg)}
.row.active{background:rgba(255,255,255,.08)}
.row .ic{width:24px;height:24px;border-radius:6px;background:rgba(255,255,255,.08);display:inline-flex;align-items:center;justify-content:center;flex:none}
.row .tag{margin-left:auto;color:#C2C2C7;font:400 12px/1 var(--mono)}
kbd{font:500 12px/1 var(--mono);background:rgba(255,255,255,.08);border:1px solid var(--border);border-radius:4px;padding:3px 6px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:8px;border:1px solid transparent;
  font:500 14px/1 var(--sans);cursor:pointer;box-shadow:none;
  background:var(--accent);color:#fff;transition:opacity .2s}
.btn:hover{opacity:.9}
.btn-outline{background:transparent;color:var(--fg);border-color:var(--border)}
.btn-outline:hover{background:rgba(255,255,255,.06)}

.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 10px;font:500 12px/1.6 var(--sans);
  background:rgba(255,99,99,.14);color:var(--accent);border:1px solid rgba(255,99,99,.3)}
.input{height:40px;width:100%;border-radius:8px;border:1px solid var(--border);
  background:rgba(255,255,255,.04);padding:0 12px;font:400 14px/1 var(--sans);color:var(--fg);box-shadow:none}
.input::placeholder{color:#C2C2C7}
.input:focus{outline:none;box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 30%, transparent)}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:0.01ms!important;transition-duration:0.01ms!important}
}
</style>
</head>
<body>
  <main style="max-width:680px;margin:0 auto;padding:48px 24px">
    <div class="glow" style="border-radius:16px;padding:24px">
    <span class="badge">Raycast</span>
    <h1 style="margin-top:12px">效率工具，暗色毛玻璃。</h1>
    <p class="muted">暗色半透毛玻璃悬浮在微红氛围光上，天生为键盘而生。</p>
    <div class="palette" style="border-radius:12px;margin-top:20px;overflow:hidden">
    <input class="input" placeholder="Search commands |" style="border:0;border-bottom:1px solid var(--border);border-radius:0;background:transparent">
    <div style="padding:8px">
    <div class="row active"><span class="ic">⚡</span>Quicklinks &amp; Snippets<span class="tag">Command</span></div>
    <div class="row"><span class="ic">⌘</span>Window Management<span class="tag">System</span></div>
    <div class="row"><span class="ic">◉</span>Clipboard History<span class="tag">Extension</span></div>
    </div>
    <div style="display:flex;gap:12px;align-items:center;border-top:1px solid var(--border);padding:10px 14px;font-size:13px"><span style="color:var(--accent)">Raycast</span><span style="margin-left:auto;color:var(--muted-fg)">Open ↵&nbsp; Actions <kbd>⌘K</kbd></span></div>
    </div>
    </div>
  </main>
</body>
</html>
```
## 9. Reproduction prompt (verbatim from the image)

Copy this prompt to an AI / Cursor / v0 to reproduce the look:

```text
Raycast 效率毛玻璃风：深炭底 #111113 垫珊瑚红微光，主浮层用暗色半透玻璃 backdrop-blur + 1px 顶内高光，列表聚焦行提亮配底部快捷键条。
```

## 10. Checklist when generating a page in this style

1. Start from the §2 token block (primary theme exact; adapted theme only if the page needs both).
2. Fonts per §3; numbers/timestamps in the mono stack.
3. Signature detail from §4 present and correct.
4. One accent-filled primary action per view; everything else outline/ghost.
5. Focus ring on every interactive element; hit targets ≥36px; honor `prefers-reduced-motion`.
6. Check the page against the original image: [`assets/10-styles/07-raycast.jpg`](assets/10-styles/07-raycast.jpg).
7. Contrast: `--fg` and `--muted-fg` ≥ 4.5:1 on `--bg` and `--card` (ratios in §2).
## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §5, and the starter in §8 are everything you need to build a page in the Raycast style — no other style file is required.

- **On its own:** start from the starter in §8 and build the whole page in this style.
