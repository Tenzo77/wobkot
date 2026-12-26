# Design System: wobkot — PS4 Exploit Host

## 0. Dials
VARIANCE: 4 | MOTION: 1 | DENSITY: 8

## 1. Atmosphere
A flat charcoal terminal readout. Restrained, low-saturation, no gradients, no glow, no floating cards. Every element earns its place: what console is connected, which firmware it accepts, how often the exploit succeeded, and what the runtime printed.

## 1b. Signature element (mandatory, exactly one)
**One continuous session readout** — the status line, host facts, success rate, and execution log share a single left-aligned monospace surface divided only by functional hairlines, so the page reads like one live `wobkot` session rather than a dashboard of cards. It lives in layout and materiality, and it belongs to this product: an exploit host whose real content is its own runtime output.
Sustained in: header status, left info rail with aligned key/value rows, and the execution log beside it under one hairline grid.

## 2. Palette and roles
- **Charcoal** (`#101311`) — canvas, off-black, never `#000000`
- **Hairline** (`#2a332d`) — functional row dividers and the rail boundary
- **Chalk** (`#e3e9e4`) — primary text
- **Ash** (`#8d9a90`) — labels and metadata
- **Terminal green** (`#7cc99c`, saturation ~38%) — the single UI accent: status dot, success rate
- **PS4 blue** (`#0070D1` with `#2b9cff` glitch split, ~26% opacity) — background atmosphere only: user-supplied ASCII PlayStation emblem, 65% of frame height, `pointer-events: none`, never a UI control color

No neon, no purple/blue glow, no competing UI accent.

## 3. Typography
- Bundled `"WobkotMono"` via `@font-face` using `fonts/LiberationMono-{Regular,Bold}.woff` with `.ttf` fallback (SIL OFL 1.1, `fonts/OFL.txt`), then `ui-monospace, "Liberation Mono", Menlo, Consolas, monospace`. WOFF1 + TTF only — PS4 WebKit does not support WOFF2. All four font files are listed in `wobkot.cache` so the console renders the exact same glyphs offline as the desktop preview.
- Hierarchy by size, weight, and color rather than screaming display type: `1rem` brand with a `0.75rem` muted `by Tenzo77` credit, `clamp(1.1rem, 1.5vw, 1.5rem)` heading, `0.875rem` body, `0.8125rem` log.
- Banned: Inter, generic webfont CDN, serif in a tool UI. No network font request — all font assets come from the offline app cache.

## 4. Components
- **Rows, not cards:** host facts use a definition list with `border-top` hairlines; grouped labels, values, and units at reading size. No interactive controls.
- **Loading state:** the deferred `src/main.js` startup leaves the log pane in its empty state until output arrives.
- **Empty state:** `#console:empty::before` prints a short placeholder that disappears on the first `logger.append`, so the log text stays clean.
- **Error state:** `window.onerror` and `window.onunhandledrejection` write `[-]` lines into `#console`; the failure counter and success rate update through `wobkotExploitFail`.

## 5. Layout
- Fixed viewport with `overflow: hidden` and a centered **3:2 (1.5:1)** frame bounded by one hairline, so wider screens gain side margins instead of stretching and the page never scrolls; only `#console` scrolls internally.
- Header holds `wobkot` + muted `by Tenzo77` on the left and the status line on the right. The muted `cache vN` label sits at the bottom-left of the overview column (`N` comes from `CACHE_VERSION` in `CacheMaker.py`, which keeps `wobkot.cache` and the label in sync).
- Below it a two-zone flex row: a `32%` left info rail (heading with firmware range, platform, success rate) and a right execution log that takes all remaining height.
- Collapses on portrait or near-square viewports (max-width 768px in portrait, or aspect ratio ≤ 1.1) to one column with page scrolling; no horizontal scroll; no absolute stacking or overlaps.
- PS4 WebKit compatibility: flexbox with `-webkit-` prefixes instead of CSS Grid/minmax, `vh` fallbacks before `dvh`/`clamp`, `-webkit-clip-path` on glitch slices, and a `layout()` function that sets exact frame dimensions (3:2) and ASCII logo size (65% of frame height) from `window.innerWidth/innerHeight` — no reliance on `aspect-ratio`, `container-type`, or `cqh`.
- Offline cache updates: `index.html` declares `manifest="wobkot.cache"` and handles `updateready` with `swapCache()` + reload, so a manifest version bump refreshes the console without relying on `cache.html`.

## 6. Motion
- MOTION 1 (as requested): ASCII background uses the referenced glitch style — `::before`/`::after` pseudo-element color slices driven by `attr(data-ascii)` plus a small JS scramble/tear frame every 85ms, both disabled under `prefers-reduced-motion: reduce`. No UI animation, no scroll choreography, no loading spinner.

## 7. Anti-patterns (BANNED)
Inter, pure black, neon gradients, glows, purple/blue presets, three identical cards, pill badges, decorative SVG icons, traffic-light dots, uppercase mono eyebrows, repeated giant names, 01/02 numbering, fake copy cliches ("Elevate", "Seamless"), invented claims or commands, emoji, custom cursors.

## 8. Source and license
Art direction follows Taste Skill 2.6 (`https://github.com/Leonxlnx/taste-skill`, MIT, Leonxlnx) — dashboard "inline"/workspace discipline — combined with antislop-web bias correction. No third-party assets, fonts, or components were copied.
