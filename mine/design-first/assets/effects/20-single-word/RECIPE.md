# 20 · Single word hero

**What it is:** the whole first screen is one huge word and four quiet corners (brand, place, one line of copy, one button, a live status). The word is alive in a way that belongs to the business: here it slowly rises past a dashed "proving mark" and settles, like dough in a tin, warm oven light breathes up through its lower half, and flour drifts past.

**Use for:** manifesto brands, bakeries, food and drink, perfume and fashion drops, studios with one strong idea, launch teasers, sleep/calm products. **Avoid for:** products that need explaining on the first screen, shops, SaaS, anything where the visitor must compare options; brands without a word that carries the idea.

**Fits directions:** type-led, editorial, crafted, warm minimal (also dark cinematic with a light word on a dark ground).

**Build:**
1. Grid of three rows: corners (auto) / stage (1fr) / corners (auto), `height:100svh`. The word is a `<span>` in the `<h1>` (`aria-hidden`) next to a visually hidden full sentence.
2. Fit in JS after `document.fonts.load()` (race 1.5 s): set 100 px, read `offsetWidth/offsetHeight`, font size = `min(availW/w, availH/h) × 100` with availH = 92 % of the stage row. CSS fallback `min(33vw, 52vh)`.
3. Type: one serif, regular weight, lowercase, tracking −0.05 em, the period kept — the precision of the type is the whole design.
4. The live detail must come from the brand's world (bakery → proving; perfume → slow haze; sleep → breathing). Here: one rAF drives a phase `ph = (1 − cos(2πt/7 s))/2`; the word gets `scale(1 + .012·ph, 1 + .06·ph)` with `transform-origin` at the baseline (a 0×0 inline-block in the word sits on it: read its `offsetTop`).
5. The proving mark: a dashed 1.5 px line at `baseline − x-height` (x-height from `ctx.measureText('o').actualBoundingBoxAscent`), behind the word, with "In the tin 22:00" on the left and a live "+0.0 % … +6.0 %" on the right, so the visitor sees what is moving.
6. Light: the word has `background-clip:text` with a gradient (cream 0–48 % → warm 100 %) sized 220 % tall; `background-position-y = 55 % × ph` lifts the warm light into the letters at the top of each breath.
7. Ground: radial warm glow from below, edge vignette, SVG-turbulence grain at 22 % `overlay`. Flour: 46 canvas specks (22 on phones), 0.6–2.2 px, 6–20 px/s down with a slow sine sway.
8. Pause button in the status corner (WCAG 2.2.2); the loop stops when the tab is hidden or the hero is off-screen and resumes in phase. `?preview` needs nothing extra.

**Phone:** the word still fits the width (smaller, ~110 px), the copy, a full-width 54 px button and the status stack at the bottom; the right-hand mark label is dropped (it would sit on the tall letter).

**Reduced motion:** the word stands still at rest, no flour, no light movement; the mark stays as a static detail, the Pause button is hidden.

**Pitfalls:**
- Sizing by height instead of width: long words run off the side. Fit by width first, then cap by height.
- A strike-like line across the word reads as "crossed out" — keep any line behind the letters or outside them.
- `transform` from a CSS entrance animation and from the loop fight each other on the same element; drive the word from one place.
- `background-clip:text` hides the word if the property is unsupported — keep a solid-colour fallback in `@supports not`.
- Tall ascenders and descenders (f, p) make the box higher than the visible word; measure, don't guess with `line-height`.

**Weight:** ~3 KB of JS, one Canvas 2D layer of ~50 dots, no images; one web font.
