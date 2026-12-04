# 18 · Auto-scrolling work wall

**What it is:** the whole background is a wall of project cards, photos and coloured client tiles, tilted a few degrees and running past the edges. Its columns drift up and down for ever at slightly different speeds; the column under the cursor slows to a crawl so a card can be read and clicked. The headline sits in a soft paper-coloured clearing in the middle.

**Use for:** design and brand studios, agencies, photographers, illustrators, architects, galleries, template or asset marketplaces: anyone whose proof is a lot of visual work. **Avoid for:** fewer than ~12 pieces of work (the repeat shows), a single product, calm luxury or medical brands, pages that need the visitor to read a long first screen.

**Fits directions:** playful, editorial, bright tool/product, type-led centre over busy imagery.

**Build:**
1. Markup: `.wallwrap` (absolute, inset 0, masked) > `.wall` (absolute, centred, `width:max(150vw,1500px)`, `height:max(170vh,1300px)`, `rotate(-8deg)`, `display:flex; gap:18px`) > `.col` × N. Columns: 7 at ≥1024px, 6 at tablet, 4 on phones; column width = (wall width − gaps) / N.
2. Cards: white photo cards (`aspect-ratio` 4/5, 1/1, 3/4, 4/3 mixed, mono caption "client · discipline") and colour tiles (client name in Inter 800, −0.035em, a small line mark). Give every card an explicit `aspect-ratio` so heights are known before images load.
3. Each column gets a SET of 5 cards; measure the set height `h` (+ one gap), then repeat the set until the column covers the wall height + one set. Move with `translate3d(0, (y mod h) − h, 0)`: the jump from h back to 0 lands on an identical card, so the loop has no seam.
4. Speeds 30–46 px/s, sign alternates per column (down, up, down…), never two neighbours equal. One rAF loop, `dt` capped at 50 ms. Start from standstill: speed × smoothstep(ramp over 1.4 s) after load.
5. Hover: `pointerenter` on a column sets its target factor to 0.12; the factor eases `f += (target − f)·min(1, dt·5)` so the column brakes and restarts smoothly; its cards scale 1.015.
6. Legibility: mask the wall wrapper with a radial gradient (`ellipse 44% 40%`, 6–10 % alpha in the middle → opaque at the edge) so the wall dissolves into the page colour behind the copy, plus a solid paper block behind the copy with a 90px soft shadow of the same colour, and top/bottom paper fades for nav and chips. Never put the headline straight over moving photos.
7. A real "Auto-scroll on · pause" button (WCAG 2.2.2: moving content over 5 s needs a pause) and a quiet count chip at the bottom.
8. Pause the loop when the tab is hidden or the hero is off-screen (IntersectionObserver). Rebuild columns on resize (debounced 150 ms).

**Phone:** 4 narrower columns, 12px gaps, smaller card padding, captions keep only the client; the clearing becomes a wider, flatter ellipse; nav links and email collapse into a menu button; buttons 48px.

**Reduced motion:** the loop never starts, the wall stands still (random offsets so it does not look empty), the toggle shows "Paused · play".

**Pitfalls:**
- Use `transform`, never `top`/`margin`, and keep the card count modest (~5 × N × repeats ≈ 100–140 nodes); 300+ images moving at once drops frames on phones.
- Measure set height only after layout with the final column width; measuring before fonts/widths settle leaves a visible hop at the loop point.
- A tilted wall must be bigger than the viewport diagonally, or empty corners show (≥150vw × 170vh at −8°).
- `elementsFromPoint`-based contrast tools ignore elements with `pointer-events:none`: give the copy block a real background, not only a gradient layer.
- Do not let the hover slow-down depend on the copy layer: it covers the centre columns, so only the outer columns react there.

**Weight:** ~3 KB of JS, CSS transforms only; reuses 12 photos already on the page (~70–110 KB each as webp). GPU: one composited layer per column.
