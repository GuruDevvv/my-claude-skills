# 17 · Interactive globe

**What it is:** a dark dotted Earth slowly turns beside the headline; continents are made of small dots, glowing arcs fly between cities along great circles, and the destination city pulses when an arc lands. The visitor can grab it and spin it; it keeps coasting and settles back to the idle spin.

**Use for:** payments, logistics, travel, networks, telecom, remote-team tools, anything whose promise is "everywhere". **Avoid for:** local businesses, cozy/handmade brands, products with no geographic story (it becomes decoration and costs CPU).

**Fits directions:** dark cinematic, tool/product, editorial (on a light page: dark dots on paper, no glow).

**Build:**
1. Land mask without network: an equirectangular bitmap 240×120 (1.5° per cell), run-length encoded into a ~1.3 KB string (runs alternate water/land, base-31 digits with a continuation flag). Generate it once at build time from any public-domain coastline (Natural Earth 1:110m) by point-in-polygon per cell; cut everything south of −60°.
2. Dots: for each latitude ring every `DOT_STEP` (1.55° desktop, 2.1° phone) place `round(360·cos(lat)/step)` points, offset every other ring by half a step; keep those on land. Store as unit vectors in a `Float32Array` (~4–6k dots).
3. Orthographic projection: rotate by yaw around Y, then by tilt (~0.30 rad) around X; screen = centre + (x, −y)·R; `z > 0` is the front.
4. Draw order per frame: atmosphere radial glow (R·0.9 → R·1.32) → back dots at alpha 0.10 → semi-opaque body (radial gradient, light from upper left, 1px rim) → front dots in 5 brightness buckets by `z` (one `fill()` per bucket, radius and alpha grow with `z`) → arcs → cities.
5. Arcs: pick two cities (origin on the visible side), slerp 64 points between their vectors, multiply each by `1 + lift·sin(πt)` with `lift = 0.06 + 0.32·angle/π`. Life: head grows with ease-out (1.3 s + 0.9 s per radian), hold 0.5 s, tail retracts with smoothstep 0.7 s. Brightness and width rise within 0.22 of the head; a radial-gradient comet sits on the head. A segment is hidden only when it is both behind (`z < 0`) and inside the disc, so high arcs stay visible over the limb.
6. On arrival: city ring pulse (2 rings, 1.4 s, radius 4 → 30 px), a fading mono label, and a new line in the "last payouts" feed.
7. Drag: pointer events with capture; `yaw += dx/R`, `tilt += 0.8·dy/R` clamped to [−0.2, 0.95]; velocity is smoothed during the drag. On release velocity decays `exp(−2.2·dt)` toward the idle spin (0.12 rad/s), tilt eases back.
8. `?preview`: every ~5–6 s a visible cursor ring fades in, presses, drags across the globe for 1 s with ease-in-out and releases, so inertia shows by itself.
9. Live numbers: a volume counter ticking every 120 ms, median time jittering on arrivals, UTC clock.

**Phone:** globe moves above the text (stage ~118vw wide, centred, partly cropped), copy starts below it; fewer dots (2.1° step), labels skipped when R < 150; nav links and the feed card hide; stat labels 12px, buttons full-width halves, 44px+ tap targets. `touch-action: pan-y` keeps vertical page scroll working over the globe.

**Reduced motion:** no loop. One static frame at a good angle with seven finished arcs and three feed lines; dragging still redraws without inertia.

**Pitfalls:**
- 5k `arc()` calls per frame is fine only when batched into a few paths; per-dot `fill()` or `shadowBlur` kills mobile frame rate.
- Cap the canvas at DPR 2 and rebuild dots on resize, or retina phones push 4× pixels.
- Arc occlusion by `z` alone cuts high arcs at the limb; test against the disc too.
- Keep the copy above the canvas in z-order but give the copy container `pointer-events:none` (children `auto`), otherwise the empty text column blocks dragging where they overlap.
- Pause on `visibilitychange` and via IntersectionObserver; a spinning globe otherwise burns battery off-screen.

**Weight:** ~23 KB HTML including JS and the 1.3 KB land mask; no images; Canvas 2D, ~3–5 ms per frame on a laptop.
