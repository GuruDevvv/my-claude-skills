# 27 · Isometric scene hero

**What it is:** a small, living isometric world on a floating block next to the headline: delivery vans loop a ring road and stop at doors, a drone shuttles from the depot roof, clouds drift with their shadows, chimney smoke rises, a pond shimmers. Each drop pops a toast and bumps a live counter in the copy; clicking a house sends the drone there.

**Use for:** logistics and delivery, civic and city services, proptech, games, kids' products, any "your little world / network" story. **Avoid for:** luxury, editorial, finance, products with nothing physical to show; brands that need photography to be trusted.

**Fits directions:** playful, illustrated/flat colour, tool/product, light and friendly.

**Build:**
1. Canvas 2D, DPR ≤ 2. The world is a 10×10 text map (one character per tile: grass, road, water, house, bakery, shop, depot, tree, paving), so the layout is edited as ASCII, not code.
2. Projection: `P(x, y, z) = [ox + (x − y)·T/2, oy + (x + y)·T/4 − z·T]`. Tile size `T = min(W / (N + 0.6), H / (N/2 + 4))`: fits width and height (clouds and roofs above, slab and shadow below), so it never overflows a short or wide screen.
3. Draw order: soft floor shadow (radial gradient squashed to 12%) → slab sides (dirt + a grass lip + strata lines) → flat tiles (checkered grass, road with dashes, paving, water with moving glints) → cloud shadows, clipped to the island → **painter's sort** of everything standing by `x + y` of its centre (houses, trees, vans, the 2×2 depot) → smoke, drone, clouds, toasts.
4. `box(x, y, w, d, h)` draws the two visible sides (+y left, +x right) and the top; houses add a gable roof (back slope darker, gable end, front slope) and a window per face. Colour per face, not per light: top lightest, right darkest.
5. Vans follow a closed list of road-cell centres; position = linear interpolation along it, kept to the left lane by ±0.16 tile. Every 2.6–5 s a van stops 0.9 s, the nearest house gets a toast (rise 0.35 tile in 0.5 s, hold, fade over the last 20% of 2.2 s) and the counter goes up.
6. Drone: take off 0.5 s → cruise at z 1.25 with smoothstep easing (2.2 tiles/s) → dip to the roof and drop (blue toast) → fly back. Its ground shadow moves under it. A queue holds clicked targets; idle visitors get a flight every 7 s.
7. Picking: project each house's footprint and roof peak to a screen box, take the front-most (largest `x + y`) box under the pointer; hover lights the roof and outlines it. Keyboard: the canvas is focusable, arrows cycle houses, Enter sends the drone; an `aria-live` line says where it went.
8. `?preview`: a drone flight every 3.5 s with the target house highlighted for 1.2 s; the vans and toasts run as normal.

**Phone:** the scene goes above the headline at `min(36svh, 300px)` tall, the hint card hides; tap a house works the same.

**Reduced motion:** one still frame (vans parked on the ring, no clouds moving, no smoke, no shimmer); a tap still shows a toast.

**Pitfalls:**
- Sorting by tile index instead of object centre puts vans under roofs at corners; give multi-tile objects their centre (`x + y + size`).
- Recompute `T` from both width and height on every resize, or a 2000×1000 window crops the clouds and the slab.
- Toast text drawn with `T` alone becomes unreadable on phones: floor it (≥ 11 px × DPR).
- `ctx.filter = blur()` for the floor shadow is slow and missing in Safari; use a squashed radial gradient.
- Keep randomness seeded (roof colours) so the town looks the same on every load.

**Weight:** ~11 KB of JS, no images; about 250 small polygons per frame, fine on any phone.
