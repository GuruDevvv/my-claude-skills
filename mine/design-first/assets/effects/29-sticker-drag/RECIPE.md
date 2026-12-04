# 29 · Draggable stickers hero

**What it is:** a giant headline with die-cut stickers slapped over it. Visitors grab a sticker with a mouse or a finger: it lifts with a bigger shadow, tilts with the speed of the hand, and when thrown keeps sliding and spinning with friction, bouncing off the edges. Idle stickers sway a little. Shuffle throws them all; Tidy up puts them back.

**Use for:** creative and branding studios, agencies, youth, snack and drink brands, festivals, merch shops, portfolios with a sense of humour. **Avoid for:** finance, health, legal, B2B SaaS, any page where the headline must read cleanly at a glance (stickers cover letters on purpose).

**Fits directions:** playful, loud colour, type-led (condensed display), zine/collage.

**Build:**
1. Headline in HTML (Anton, 3 lines, `font-size: min(21vw, (100svh − 250px)/2.6)`), stickers in an absolute layer above it; the layer has `pointer-events:none`, each sticker `pointer-events:auto; touch-action:none`.
2. Each sticker is a `<button>` with inline SVG art. Die-cut look: the shape gets a 12–14 px white stroke under its fill (`paint-order:stroke`, round joins), plus two stacked `drop-shadow` filters. Text inside uses the page fonts.
3. Positions are data: centre x/y in % of the hero, rotation, size factor; separate sets for desktop (8) and phone. Store positions as fractions so a resize keeps the composition.
4. Drag with Pointer Events and `setPointerCapture`: on down, lift (`scale 1.08`, bigger shadow, z-index to the top); on move, follow with the grab offset, keep the last ~90 ms of samples, tilt `= clamp(vx × 0.012, ±14°)` eased 0.3 per event.
5. On release, velocity from the samples (cap 2600 px/s), then a rAF loop: `v *= exp(−3.2·dt)`, `vr = vx × 0.045` deg/s decaying `exp(−2.6·dt)`, bounce off bounds with 0.45 restitution. Bounds keep 32% of the sticker inside the hero and stop above the button row, so a throw never buries the CTA. The loop runs only while something moves.
6. Idle sway: CSS keyframes on an inner span (±1.6°, 4.6 s, staggered delays), paused while held or sliding; the transform for position lives on the outer element so they never fight.
7. Keyboard: stickers are focusable buttons with labels; arrows move 24 px (Shift 72), Q/E rotate 10°. Shuffle and Tidy up are real buttons.
8. `?preview`: a hand marker moves to one sticker every 3.4 s, picks it up, drags it along an arc and flicks it; the layout resets every ~12 throws so it stays readable.

**Phone:** stickers at `min(27vw, 15svh)` with their own positions around and under the headline, the hint note and the Shuffle/Tidy row hide, the kicker hides on short screens; finger drag works the same.

**Reduced motion:** no sway, no inertia (a sticker stays where it is dropped), no tilt; Shuffle places stickers at random without flying.

**Pitfalls:**
- Without `touch-action:none` the page scrolls instead of dragging on phones; keep it on stickers only, not on the whole hero.
- Velocity from the last two events is jittery; average over ~90 ms and ignore it if the pointer stood still before release.
- Animating `filter: drop-shadow` every frame is expensive: change it only on grab/drop with a short transition.
- Text inside SVG is invisible to automated contrast checkers (they report it against the hero colour): check sticker text by eye.
- Stickers must not hide the main button on load; place them by hand, not at random.

**Weight:** ~6 KB of JS, ~7 KB of inline SVG, no images; transforms only, so it runs at 60 fps on old phones.
