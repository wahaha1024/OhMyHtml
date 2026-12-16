# ObsidianUI — Design System Reference

> **元数据** — 温度：安静 · 适配媒介：仪表盘、文档、开发者工具、admin 界面 · 纯 HTML 还原度：≈95% · 中文排印：Inter 无中文，回退苹方/思源黑；tracking-tighter 只用于英文大标题

> Standalone style in the [html-styles](README.md) repository. Self-contained — use it on its own, or mix it with another style (see [recipes/obsidian-plus-glass.md](recipes/obsidian-plus-glass.md) for one optional combination).

Source: [`Atharvsinh-codez/ObsidianUI`](https://github.com/Atharvsinh-codez/ObsidianUI)
(React & Tailwind CSS Components Library, MIT, 705★, `main` branch, studied 2026-12-06)
Site: https://www.obsidianui.dev · Docs: https://www.obsidianui.dev/docs
Stack: Next.js 16 (App Router) · React 19 · Tailwind CSS v4 · shadcn/ui ("new-york" preset, `baseColor: neutral`, `cssVariables: true`) · `motion` (framer-motion successor) · TypeScript.
Distribution: shadcn registry — components are copied into your repo as source (`npx shadcn@latest add https://www.obsidianui.dev/r/<component>.json`), not installed as a package.

## 1. The "Obsidian" look, in a few sentences

Monochrome and precise. There is **no brand hue**: the whole interface is neutral (near-black text on white, pure-black dark mode) and color appears only where content or a deliberate effect puts it (charts, rainbow/aurora effects). Surfaces are flat with hairline 1px borders, small radii, and very restrained shadows — depth comes from borders and typography, not elevation. Display type is tight, bold, large (Inter Tight, `tracking-tighter`), body type is Inter. Motion is short, smooth, and functional (0.22–0.32s ease-out); the only playful moments are the signature effects (rainbow button, aurora background, glass, prism). The name is literal: dark mode is **pure black** (`#000000`), like obsidian glass.

Use it for: dashboards, docs, dev tools, component libraries, admin/product UIs, any minimal monochrome product — especially dark-first ones.
Do **not** use it as-is for: brand-heavy colorful marketing, playful/illustrated products, or anything that needs a strong brand color (the system has no accent color by design — if you need one, add it as a single accent ramp, see §9).

## 2. Color palette (exact tokens)

Tokens live in `src/app/globals.css` as CSS variables, written in **OKLCH** (per the repo's `better-colors` skill: oklch is the default notation for new systems; never mix notations). Hex values below are exact conversions of the repo's oklch values — use the oklch in Tailwind v4, the hex in plain CSS/HTML.

### Light (`:root`) — default

| Token | OKLCH | Hex | Role |
|---|---|---|---|
| `--background` | `oklch(1 0 0)` | `#ffffff` | Page background |
| `--foreground` | `oklch(0.145 0 0)` | `#0a0a0a` | Body text |
| `--card` / `--card-foreground` | `oklch(1 0 0)` / `oklch(0.145 0 0)` | `#ffffff` / `#0a0a0a` | Card surface / text |
| `--popover` / `--popover-foreground` | `oklch(1 0 0)` / `oklch(0.145 0 0)` | `#ffffff` / `#0a0a0a` | Popover, dropdown, dialog |
| `--primary` | `oklch(0.205 0 0)` | `#171717` | Primary button fill (near-black) |
| `--primary-foreground` | `oklch(0.985 0 0)` | `#fafafa` | Text on primary |
| `--secondary` / `--secondary-foreground` | `oklch(0.97 0 0)` / `oklch(0.205 0 0)` | `#f5f5f5` / `#171717` | Secondary button |
| `--muted` / `--muted-foreground` | `oklch(0.97 0 0)` / `oklch(0.556 0 0)` | `#f5f5f5` / `#737373` | Muted surface / secondary text |
| `--accent` / `--accent-foreground` | `oklch(0.97 0 0)` / `oklch(0.205 0 0)` | `#f5f5f5` / `#171717` | Hover/accent surface |
| `--destructive` | `oklch(0.577 0.245 27.325)` | `#e7000b` | Danger fill |
| `--border` / `--input` | `oklch(0.922 0 0)` | `#e5e5e5` | Borders, input borders |
| `--ring` | `oklch(0.556 0 0)` | `#737373` | Focus ring |
| `--sidebar` / `--sidebar-foreground` | `oklch(0.985 0 0)` / `oklch(0.145 0 0)` | `#fafafa` / `#0a0a0a` | Sidebar |
| `--sidebar-primary` | `oklch(0.205 0 0)` | `#171717` | Sidebar active item |
| `--sidebar-accent` | `oklch(0.97 0 0)` | `#f5f5f5` | Sidebar hover |
| `--sidebar-border` / `--sidebar-ring` | `oklch(0.922 0 0)` / `oklch(0.708 0 0)` | `#e5e5e5` / `#a1a1a1` | Sidebar border/ring |
| `--site-chrome` | `oklch(0.97 0 0)` | `#f5f5f5` | Site chrome (header/footer band) |
| `--docs-panel` | `oklch(1 0 0)` | `#ffffff` | Docs panel |

Charts (light): `--chart-1` `#f54900` (orange) · `--chart-2` `#009689` (teal) · `--chart-3` `#104e64` (dark teal) · `--chart-4` `#ffb900` (amber) · `--chart-5` `#fe9a00` (orange-amber).

### Dark (`.dark`) — pure black

| Token | Value | Hex | Role |
|---|---|---|---|
| `--background` | `#000000` | `#000000` | Page background (pure black, not dark gray) |
| `--foreground` | `oklch(0.985 0 0)` | `#fafafa` | Body text |
| `--card` / `--popover` | `#000000` | `#000000` | Card / popover surface (same as bg; borders define them) |
| `--card-foreground` / `--popover-foreground` | `oklch(0.985 0 0)` | `#fafafa` | Text on card/popover |
| `--primary` | `oklch(0.985 0 0)` | `#fafafa` | Primary button fill (white on black) |
| `--primary-foreground` | `oklch(0.205 0 0)` | `#171717` | Text on primary |
| `--secondary` / `--muted` / `--accent` | `#000000` | `#000000` | Secondary/muted/accent surfaces (same as bg) |
| `--secondary-foreground` / `--accent-foreground` | `oklch(0.985 0 0)` | `#fafafa` | Text on those surfaces |
| `--muted-foreground` | `oklch(0.708 0 0)` | `#a1a1a1` | Secondary text |
| `--destructive` | `oklch(0.396 0.141 25.723)` | `#82181a` | Danger fill (dark red) |
| `--destructive-foreground` | `oklch(0.637 0.237 25.331)` | `#fb2c36` | Danger text |
| `--border` / `--input` | `#1a1a1a` | `#1a1a1a` | Borders, input borders |
| `--ring` | `oklch(0.708 0 0)` | `#a1a1a1` | Focus ring |
| `--sidebar` | `#000000` | `#000000` | Sidebar |
| `--sidebar-primary` | `oklch(0.488 0.243 264.376)` | `#1447e6` | Sidebar active (blue — the one dark-mode blue) |
| `--sidebar-border` / `--sidebar-ring` | `#1a1a1a` / `oklch(0.439 0 0)` | `#1a1a1a` / `#525252` | Sidebar border/ring |
| `--site-chrome` / `--docs-panel` | `#0f0f0f` / `oklch(0.17 0 0)` | `#0f0f0f` / `#0f0f0f` | Site chrome / docs panel |

Charts (dark): `--chart-1` `#1447e6` (blue) · `--chart-2` `#00bc7d` (green) · `--chart-3` `#fe9a00` · `--chart-4` `#ad46ff` (purple) · `--chart-5` `#ff2056` (pink-red).

### Effect colors (the only saturated hues in the system)

- Rainbow hero: `--rainbow-blue: 217 91% 60%` (`#3b82f6`) · `--rainbow-pink: 330 81% 60%` (`#ec4699`) · `--rainbow-cyan: 180 77% 50%` (`#1de2e2`).
- Rainbow button: `--color-1: 0 100% 63%` (red) · `--color-2: 270 100% 63%` (violet) · `--color-3: 210 100% 63%` (blue) · `--color-4: 195 100% 63%` (cyan) · `--color-5: 90 100% 63%` (lime).
- Glass border: light `rgba(0,0,0,0.15)`, dark `rgba(255,255,255,0.2)`.

### Color rules (from `skills/better-colors`)

- One neutral ramp + one accent ramp + only the status ramps actually rendered. One color = one meaning (never reuse the accent hue for static text). One filled primary action per view; peers stay neutral. Semantic tokens only — components never reference a primitive like `--blue-500` directly. Dark mode is not a mechanical inversion: vividness is reduced and pairs are rechecked in both appearances.

## 3. Typography

Fonts (loaded in `src/app/layout.tsx` via `next/font/google` + Fontshare):
- **Body / default: Inter** (`--font-inter`), antialiased, `-webkit-font-smoothing: antialiased`.
- **Display / headings: Inter Tight** (`--font-inter-tight`, weights 400/500/700) — the default font of the site.
- **Body alt: Geist** (`--font-geist`); **Satoshi** (`--font-satoshi`, Fontshare, weights 300/400/500/700/900).
- **Display accents (use sparingly):** Pixelify Sans (pixel headings), Six Caps (ultra-condensed animated text), Playfair Display (elegant serif headings), Bebas Neue, Outfit.
- **Mono:** `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace` (code, tables, tabular data).

Role scale (from `skills/better-typography`; Tailwind scale `text-xs`–`text-9xl` is the ready-made alternative):

| Role | Size | Line-height | Weight |
|---|---|---|---|
| Display | 36px (`2.25rem`) | 1.1 | 600 |
| Title | 24px (`1.5rem`) | 1.2 | 600 |
| Heading | 18px (`1.125rem`) | 1.3 | 600 |
| Body | 16px (`1rem`) | 1.5 | 400 |
| Caption | 13px (`0.8125rem`) | 1.4 | 400 |

Rules: emphasis is one weight step up (400→500), never a size change; headings slightly negative letter-spacing (`-0.02em`); small uppercase labels get positive spacing (`uppercase tracking-[0.05em]`); body copy needs neither; below 18px stay at weight 400+ (thin weights are display-only, 28px+); headings ~1.1 leading, body 1.5–1.6, anything wrapping to 3+ lines needs ≥1.4.

Hero headline pattern (from `src/components/landing/herosection.tsx`):
```html
<h1 class="font-bold tracking-tighter leading-[1.1] text-[clamp(2.25rem,12vw,5.5rem)]
           text-transparent bg-clip-text
           bg-gradient-to-b from-zinc-900 via-zinc-800 to-zinc-600
           dark:from-white dark:via-zinc-200 dark:to-zinc-400">
```
Gradient text (zinc-900→zinc-600 light, white→zinc-400 dark) is the signature headline treatment.

## 4. Spacing, radii, shadows

- **Radius:** `--radius: 0.625rem` (10px). Derived: `--radius-sm: 6px`, `--radius-md: 8px`, `--radius-lg: 10px`, `--radius-xl: 14px`. In practice: buttons `rounded-lg`, inputs `rounded-md`, cards `rounded-xl`, badges/pills/avatars/icon-buttons `rounded-full`.
- **Concentric radii (from `skills/better-ui/surfaces.md`):** nested rounded surfaces must satisfy `outerRadius = innerRadius + padding` (e.g. outer `rounded-2xl` + `p-2` → inner `rounded-lg`). Same radius on both layers looks wrong.
- **Control spacing:** 12px (`gap-3`) between adjacent bordered/filled controls; 24px around borderless controls and between unrelated groups; cards use internal `gap-6` (24px) with `px-6 py-6`.
- **Hit targets:** minimum 36–40px high. Button heights: `h-9` (36px, default), `h-8` (sm), `h-10` (lg); icon buttons `size-9`/`size-8`/`size-10`, always `rounded-full`. Input `h-9`.
- **Shadows — restrained:** `shadow-xs` is the workhorse (14 uses across primitives), `shadow-sm` for cards, `shadow-md`/`shadow-lg` sparingly, `shadow-xl` almost never. Depth comes from borders, not elevation.
- **Focus:** visible ring everywhere — `focus-visible:border-ring focus-visible:ring-ring/50 focus-visible:ring-[3px]`. Invalid state: `aria-invalid:ring-destructive/20` (+ `dark:aria-invalid:ring-destructive/40`).
- **Scrollbars:** hidden globally (`html { scrollbar-width: none; }` + `::-webkit-scrollbar { display: none; }`); `.no-scrollbar` utility for containers; code-scroll areas use a thin 4px thumb (`scrollbar-color: color-mix(in srgb, var(--muted-foreground) 35%, transparent)`).
- **Base layer:** every element's border color defaults to `var(--border)` (`:root, :root *, ::before, ::after { border-color: var(--border); }`); `body { @apply bg-background text-foreground; }`; links/buttons get `transition: color/background-color/border-color 0.2s`.

## 5. Dark / light mode handling

- `next-themes` `ThemeProvider`: `attribute="class"`, `defaultTheme="system"`, `enableSystem` — a `.dark` class on `<html>` switches themes; system preference is the default.
- Tailwind v4 custom variant: `@custom-variant dark (&:where(.dark, .dark *));` — use `dark:` classes as usual.
- Tokens are defined twice: `:root` (light) and `.dark`. Components only ever use semantic classes (`bg-background`, `text-foreground`, `bg-card`, `text-muted-foreground`, `border-border`, `bg-primary`, `text-primary-foreground`, `ring-ring`). **Never** hardcode `bg-white`, `text-black`, `bg-zinc-900`, `bg-blue-500`, etc. when the design system is attached.
- Dark mode is pure black `#000000` for background/card/popover/secondary/muted/accent; the surfaces are distinguished by `#1a1a1a` borders, not by lighter grays. Light mode is pure white `#ffffff` with `#f5f5f5` secondary surfaces and `#e5e5e5` borders.
- Reduced motion: `MotionConfig reducedMotion="user"` + a global `@media (prefers-reduced-motion: reduce)` rule that collapses all animation/transition durations to `0.01ms`.

## 6. Core components and styling patterns

52 primitives in `src/components/ui/` (shadcn new-york, `cva` variants + `cn()` from `clsx` + `tailwind-merge`, `data-slot` attributes, Radix under the hood) and 20 effect blocks in `src/components/block/`. Icons: `lucide-react` for UI, `@tabler/icons-react` for blocks.

### Button (`ui/button.tsx`) — the reference pattern
Base: `inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-lg text-sm font-medium transition-all disabled:opacity-50`, icon svg auto `size-4`, focus ring as in §4.
Variants: `default` `bg-primary text-primary-foreground hover:bg-primary/90` · `destructive` `bg-destructive text-white` (dark: `dark:bg-destructive/60`) · `outline` `border border-border bg-background shadow-xs hover:bg-accent` (dark: `dark:bg-input/30 dark:border-input`) · `secondary` `bg-secondary hover:bg-secondary/80` · `ghost` `hover:bg-accent` (dark: `dark:hover:bg-accent/50`) · `link` `text-primary underline-offset-4 hover:underline`.
Sizes: `default h-9 px-4 py-2` · `sm h-8 rounded-md gap-1.5 px-3` · `lg h-10 rounded-xl px-6` · `icon size-9 rounded-full` (+ `icon-sm`/`icon-lg`).

### Card (`ui/card.tsx`)
`bg-card text-card-foreground flex flex-col gap-6 rounded-xl border py-6 shadow-sm`; header `px-6` grid with action slot; title `leading-none font-semibold`; description `text-sm text-muted-foreground`; footer `px-6`.

### Badge (`ui/badge.tsx`)
`inline-flex items-center rounded-full border px-2 py-0.5 text-xs font-medium w-fit gap-1`; variants `default` (primary fill), `secondary`, `destructive`, `outline` (`text-foreground`, hover accent).

### Input (`ui/input.tsx`)
`h-9 w-full rounded-md border border-input bg-transparent px-3 py-1 text-base shadow-xs placeholder:text-muted-foreground selection:bg-primary md:text-sm` (dark: `dark:bg-input/30`); focus ring as in §4; `file:` styles for file inputs.

### Other primitives (same language)
`dialog`, `dropdown-menu`, `sheet`, `tabs`, `tooltip`, `popover`, `select`, `switch`, `checkbox`, `radio-group`, `slider`, `progress`, `avatar`, `separator`, `scroll-area`, `table`, `pagination`, `breadcrumb`, `command`, `calendar`, `drawer`, `sonner` (toast), `sidebar`, `carousel`, `chart`, `input-otp`, `toggle`, `toggle-group`, `button-group`, `kbd`, `empty`, `field`, `form`, `menubar`, `navigation-menu`, `context-menu`, `hover-card`, `resizable`, `skeleton`, `spinner`, `collapsible`, `input-group`, `item`, `loaders-gooey-blobs`, `raised-button`.

### Blocks (`src/components/block/`, the "wow" layer)
`v-prism` (interactive prism), `click-spark`, `parallax-slider`, `hover-img`, `discover-button`, `interactive-hover-button`, `liquid-metal`, `active-sessions`, `status-bars`, `analytics-dashboard`, `dashboard-shell`, `split-showcase`, `flip-text`, `text-stream`, `draggable-marquee`, `smooth-scroll`, `footer`, `golden-gate-404`, `art-gallery`. Each ships with a colocated `.css` file and is installed as a registry item.

## 7. Motion

Library: `motion` (`import { motion, AnimatePresence } from "motion/react"`); Tailwind/`tw-animate-css` only for simple loops and skeleton pulses; plain CSS transitions for hover/focus colors.
- Default ease: `[0.22, 1, 0.36, 1]`, duration **0.22–0.32s**; snappy chrome 0.15–0.2s.
- Springs (sparingly, not in dense UI): stiffness 300–500, damping 24–32; hover lift `whileHover={{ y: -2, scale: 1.01 }}`, tap `whileTap={{ scale: 0.98 }}`.
- Entrances: `initial={{ opacity: 0, y: 10 }}` → animate, stagger children `0.06s` with `delayChildren: 0.05`; new list item `y: 8`, `0.22s`; view switch via `AnimatePresence mode="wait"`, exit `y: -8`.
- Collapsible sidebar: width `288 ↔ 72`px, `0.28s`; labels fade/slide `x: -6 → 0`, `0.18s`; height collapses need `overflow-hidden` + `AnimatePresence initial={false}`.
- Loading dots: opacity `[0.35, 1, 0.35]`, y `[0, -2, 0]`, `0.7s` infinite, `delay: i * 0.12`.
- Prefer transforms/opacity; never animate layout on keystrokes; stable keys for `AnimatePresence`.

## 8. Signature effects (copy these, don't reinvent)

- **Rainbow button:** animated multi-hue gradient (`--color-1`…`--color-5`), `@keyframes rainbow { background-position: 0% → 200% }`, `.animate-rainbow { animation: rainbow var(--speed, 2s) infinite linear; }`.
- **Aurora background:** `@keyframes aurora-bg` (background-position sweep, `60s linear infinite`) + `aurora-blink` (opacity 1↔0.6, `2s`).
- **Infinite moving cards:** `@keyframes scroll { to { transform: translate(calc(-50% - 0.5rem)); } }`, `.animate-scroll { animation: scroll var(--animation-duration, 40s) linear infinite; }`.
- **Glass:** `.glass-border` (1px `rgba(0,0,0,0.15)` light / `rgba(255,255,255,0.2)` dark); spotlight nav + glass dock variants in `globals.css`.
- **Hero rainbow text:** gradient text + `--rainbow-*` hues (§2, §3).

## 9. Practical guidance

### Standalone HTML page (no React) — copy-paste starter

```html
<!doctype html>
<html lang="en" class="dark"><!-- remove class="dark" for light -->
<head>
<meta charset="utf-8">
<link href="https://fonts.googleapis.com/css2?family=Inter+Tight:wght@400;500;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --background:#ffffff; --foreground:#0a0a0a;
  --card:#ffffff; --card-foreground:#0a0a0a;
  --primary:#171717; --primary-foreground:#fafafa;
  --secondary:#f5f5f5; --secondary-foreground:#171717;
  --muted:#f5f5f5; --muted-foreground:#737373;
  --accent:#f5f5f5; --accent-foreground:#171717;
  --destructive:#e7000b; --border:#e5e5e5; --input:#e5e5e5; --ring:#737373;
  --radius:0.625rem;
}
.dark{
  --background:#000000; --foreground:#fafafa;
  --card:#000000; --card-foreground:#fafafa;
  --primary:#fafafa; --primary-foreground:#171717;
  --secondary:#000000; --secondary-foreground:#fafafa;
  --muted:#000000; --muted-foreground:#a1a1a1;
  --accent:#000000; --accent-foreground:#fafafa;
  --destructive:#82181a; --border:#1a1a1a; --input:#1a1a1a; --ring:#a1a1a1;
}
*{border-color:var(--border)}
body{margin:0;background:var(--background);color:var(--foreground);
  font-family:"Inter",system-ui,sans-serif;-webkit-font-smoothing:antialiased}
h1,h2,h3{font-family:"Inter Tight",sans-serif;letter-spacing:-0.02em}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;
  height:36px;padding:0 16px;border-radius:10px;border:1px solid transparent;
  font:500 14px/1 "Inter",sans-serif;cursor:pointer;
  background:var(--primary);color:var(--primary-foreground);transition:all .2s}
.btn:hover{opacity:.9}
.btn-outline{background:var(--background);color:var(--foreground);border-color:var(--border)}
.btn-outline:hover{background:var(--accent)}
.card{background:var(--card);color:var(--card-foreground);
  border:1px solid var(--border);border-radius:14px;padding:24px;
  box-shadow:0 1px 2px rgb(0 0 0/.05)}
.badge{display:inline-flex;align-items:center;border-radius:9999px;
  padding:2px 8px;font:500 12px/1.4 "Inter",sans-serif;
  background:var(--primary);color:var(--primary-foreground)}
.muted{color:var(--muted-foreground)}
</style>
</head>
<body>
  <main style="max-width:720px;margin:0 auto;padding:48px 24px">
    <span class="badge">Obsidian</span>
    <h1 style="font-size:36px;line-height:1.1;margin:16px 0 8px">Title goes here</h1>
    <p class="muted" style="font-size:16px;line-height:1.5">Body copy in muted foreground.</p>
    <div class="card" style="margin-top:24px">
      <p style="margin:0 0 12px;font-weight:600">Card title</p>
      <p class="muted" style="margin:0 0 16px;font-size:14px">Card description.</p>
      <button class="btn">Primary action</button>
      <button class="btn btn-outline">Secondary</button>
    </div>
  </main>
</body>
</html>
```

Toggle theme by adding/removing `class="dark"` on `<html>` (default is system preference in the repo).

### React + Tailwind v4 (the native way)

```css
/* globals.css — Tailwind v4, tokens in CSS, no tailwind.config.js */
@import "tailwindcss";
@import "tw-animate-css";
@custom-variant dark (&:where(.dark, .dark *));
:root { --radius: 0.625rem; --background: oklch(1 0 0); --foreground: oklch(0.145 0 0); /* …full table in §2… */ }
.dark { --background: #000000; --foreground: oklch(0.985 0 0); /* … */ }
@theme inline {
  --color-background: var(--background); --color-foreground: var(--foreground);
  --color-card: var(--card); --color-primary: var(--primary);
  --color-muted-foreground: var(--muted-foreground); --color-border: var(--border);
  --color-ring: var(--ring); --color-destructive: var(--destructive);
  --radius-sm: calc(var(--radius) - 4px); --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius); --radius-xl: calc(var(--radius) + 4px);
  --font-sans: var(--font-inter); --font-heading: var(--font-inter), sans-serif;
}
@layer base { :root, :root *, :root ::before, :root ::after { border-color: var(--border); }
  body { @apply bg-background text-foreground; } }
```
Then use only semantic utilities: `bg-background text-foreground`, `bg-card border`, `bg-primary text-primary-foreground`, `text-muted-foreground`, `ring-ring`. Wrap the app in `next-themes` `ThemeProvider attribute="class" defaultTheme="system" enableSystem`. Merge classes with `cn()` (`clsx` + `tailwind-merge`); define variants with `cva` exactly like `buttonVariants`.

### If you need a brand accent (the system has none)

Add one accent ramp and one semantic token pair (`--accent` is already taken as a neutral hover surface — do not reuse it). E.g. `--brand: oklch(0.55 0.2 250)` + `--brand-foreground: white`, used only for the single primary action per view and for links; keep everything else neutral. Do not sprinkle the accent on static text.

### Checklist when generating a page in this style

1. Start from the token block (§2 + §9 snippet), never from Tailwind's default gray/blue palette.
2. One primary action per view, near-black (light) / white (dark) fill; everything else outline/ghost/secondary.
3. Borders define surfaces — cards and dark surfaces have no fill contrast, only a `1px` border.
4. Headings Inter Tight, bold, tight tracking; body Inter 16px/1.5.
5. Radii 6/8/10/14px, concentric on nesting; shadows `shadow-xs`/`shadow-sm` only.
6. Focus ring 3px at 50% ring color on every interactive element; `aria-label` on icon-only buttons.
7. Motion 0.22–0.32s, ease `[0.22,1,0.36,1]`; honor `prefers-reduced-motion`.
8. Hide scrollbars; keep hit targets ≥36px; 12px gaps between controls, 24px between groups.

## 10. Repo map (for deeper reads)

- `src/app/globals.css` — all tokens, `@theme inline`, base layer, glass/rainbow/aurora/scroll keyframes (1909 lines).
- `src/app/layout.tsx` — fonts (Inter, Inter Tight, Geist, Satoshi, Pixelify Sans, Six Caps, Playfair Display, Bebas Neue), `ThemeProvider`, viewport theme colors (`#ffffff` light / `#000000` dark).
- `src/components/ui/` — 52 shadcn primitives (new-york).
- `src/components/block/` — 20 effect blocks (each with colocated `.css`).
- `src/components/landing/` — hero, showcase, testimonials marquee, FAQ, footer.
- `skills/better-colors/` — palette system, naming, contrast, oklch guidance. `skills/better-typography/` — type scale, font choice, spacing. `skills/better-layout/` — spacing, alignment, adaptivity. `skills/better-ui/` — surfaces, icons, enter/exit, animations. `skills/transitions-dev/` — 27 numbered micro-interaction recipes (card resize, toast, toggle, checkbox, tabs, modal, tooltip…). `skills/better-accessibility/`, `skills/better-writing/`, `skills/interface-review/`.
- `ACEBUILDER.md` — the condensed conventions (shadcn usage, motion patterns, theme/class rules). `AGENTS.md` — repo workflow.
- `components.json` — shadcn config: style `new-york`, `baseColor: neutral`, `cssVariables: true`, icon library `lucide`.

## 11. Using this style in the repo

This file is self-contained: the tokens in §2, the components in §6, and the starter in §9 are everything you need to build a page in the ObsidianUI style — no other style file is required.

- **On its own:** start from the standalone-HTML starter in §9 and build the whole page in this style.
- **Mixed (optional):** if you want to add liquid glass to floating surfaces on top of this style, see [recipes/obsidian-plus-glass.md](recipes/obsidian-plus-glass.md). That is one example recipe, not the default — this style works fine with no glass at all.
