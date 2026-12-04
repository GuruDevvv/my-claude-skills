# 08 · Bento grid hero

**What it is:** the whole first screen is a grid of rounded tiles. One big dark tile holds the headline and buttons; the small tiles are pieces of the product, each with one live detail. On load the tiles grow in one by one, then come alive: a counter ticks up while its chart draws, toggles click on, a reading wanders, a delivery dot creeps along a route.

**Use for:** SaaS and apps with several features, ops and back-office tools, marketplaces, fintech dashboards sold to non-technical buyers, any product easier to show than to describe. **Avoid for:** products with one feature (a bento of filler looks empty), luxury and art brands (it reads as "software"), content-led pages where the headline must dominate.

**Fits directions:** tool/product, editorial (warm paper + serif), playful (bright tiles), dark technical (dark tiles, mono labels).

**Build:**
1. `main.bento`: `display:grid; grid-template-columns:repeat(4,1fr); grid-template-rows:repeat(3,minmax(0,1fr))`, gap 14px, radius 24px, named areas `"main main a a" "main main photo b" "c d photo e"`. Height `calc(100svh - nav - 14..28px)`, `min-height:540px; max-height:1000px` — the grid always fills exactly one screen.
2. The big tile is a `<section>` with the real `<h1>`, lede and two buttons. Headline `font-size:min(4.3vw, 6.4svh, 76px)` so it shrinks with height too; lede `min(17px, 2.3svh)`; hide the proof line and chart legend under 760px of height.
3. Every other tile: mono uppercase label (12px) + one number or one control + one line of context. One live detail per tile, never two.
4. The HTML carries the finished state (184 covers, chart drawn, toggles on). JS resets each detail at the start of its tile's intro, so no-script visitors see a complete dashboard.
5. Intro with Web Animations on each tile: `[{opacity:0, scale(.82)}, {opacity:1, offset:.45}, {scale(1)}]`, 720 ms, `cubic-bezier(.34,1.45,.64,1)` (soft overshoot), `fill:'backwards'`, stagger 60 ms, big tile first then around it. `fill:'backwards'` hides tiles only during their delay, so nothing stays hidden if the script dies.
6. Live details start when the last tile lands: counter 0→N over 1.5 s (ease-out cubic) while the chart reveals with `clip-path: inset(0 X% 0 0)` on a `<g>` holding line + fill (stroke-dash with `pathLength` breaks under `vector-effect:non-scaling-stroke`); peak marker pops (scale .4→1, back-out) when the reveal ends; toggles flip at +700 ms, 520 ms apart; progress bar `scaleX`.
7. Continuous details: a reading changes ±0.1 every 1.8 s; a dot moves along a route with CSS `offset-path: path(...)`, its `offset-distance` driven from the same clock as an ETA text (14 s loop).
8. One rAF clock drives everything; it stops when the tab is hidden or the grid is off-screen (IntersectionObserver), and tile animations are paused with it.
9. `?preview`: the intro + live details replay every 8 s.

**Phone:** below 768px the grid becomes 2 columns with auto rows: big tile full width first (buttons stacked full width), chart tile full width, then the photo tile 1×2 next to two small tiles. The next tile peeks under the hero so the bento idea is still visible on the first screen.

**Reduced motion:** the script returns early: the finished HTML state, no intro, no ticking, no moving dot, no toggle transitions.

**Pitfalls:**
- Bento cells get short on 1280×640: content in a 1×1 tile must fit ~170px of height. Size numbers with `min(vw, svh)` and drop secondary lines by `max-height` media queries.
- White text on light tile colours fails contrast (an avatar "+5" on sage did) — check every chip.
- Too many live details at once is noise: start them after the intro, stagger them, keep the continuous ones slow.
- `preserveAspectRatio="none"` charts stretch round markers into ovals: draw markers as HTML on top, positioned in %.
- Don't make every tile the same white: one dark, one accent colour, one photo, one tint give the grid rhythm.

**Weight:** ~3 KB of JS, no libraries; one photo (~70 KB webp); GPU light (7 small composited layers during the intro).
