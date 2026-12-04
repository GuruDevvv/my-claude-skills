# 22 · Shrink-to-header hero

**What it is:** the brand name is the headline, set edge to edge across the first screen. As the visitor scrolls, the name shrinks and glides into the empty logo slot at the left of the header; once it lands, the header gets a cream background and a hairline. Scrolling back up grows it again. The page reads as one continuous object instead of "hero, then site".

**Use for:** restaurants, cafés, bakeries, hotels, magazines and journals, fashion, craft and design brands with a short, beautiful name. **Avoid for:** long names (over ~10 letters the type gets thin), names that only work in a logo lockup, SaaS pages whose first screen must explain a product, pages with very little to scroll.

**Fits directions:** editorial, warm crafted, type-led, minimal/Swiss (with a grotesk instead of a serif).

**Build:**
1. Markup: `.name-box > h1.name` (`display:inline-block; white-space:nowrap; transform-origin:0 0`), the name in an `aria-hidden` span plus a visually hidden full sentence for readers. The header has an EMPTY slot link (`width` = the end logo width, 150px desktop / 112px phone).
2. Fit: set 200px, measure, `font-size = min(200 × innerWidth / width, innerHeight × 0.34 / capHeight)` (Fraunces cap ≈ .74 em) — width-fit capped by height, so a 2000×1000 window does not push the copy below the fold. CSS fallback without JS: `clamp(72px, min(21.5vw, 34svh), 520px)`.
3. Measure the start box at scroll 0 and the end box from the slot: `s1 = LOGO_W / startWidth`, `y1` = slot centre − end height/2. Then switch the name to `position:fixed; top:0; left:0` (class `.pinned`) and give `.name-box` the measured height so nothing below jumps.
4. Distance: `dist = y0 + 0.9 × height − headerHeight` (about the name's own height, 250–420px). Progress `p = clamp(scrollY / dist)`, eased with easeInOutCubic.
5. Each scroll event: `scale = 1 + (s1 − 1)·e`, `x = lerp(x0, x1, e)`, `y = lerp(max(y1, y0 − scrollY), y1, e)`, written as one `translate3d() scale()`. The `max()` keeps the top edge from leaving the screen while the scale is still large. A fixed element moved by transform stays in step with compositor scrolling; moving an in-flow element against `scrollY` jitters.
6. Layers: header background on its own fixed layer (z 18), the name (z 19), header links and buttons (z 20), so the name passes UNDER the buttons in mid-flight and still sits on the solid bar when docked. `.solid` (bg 92 % + blur + 1px line) when p > .96.
7. Refit and re-measure after fonts load (`document.fonts.load('500 100px Fraunces')` raced with 1.5 s) and on resize (debounced, measured at scroll 0, then scroll restored).

**Phone:** end width 112px, header 64px with only "Book a table" and a menu button; the name fills the width (≈ 70px tall); copy, two equal buttons and a 3-up facts row follow; dist shrinks with the name.

**Reduced motion:** no pinning and no glide: the big name scrolls away normally and a small text logo appears in the slot (IntersectionObserver) with the solid header.

**Pitfalls:**
- Animate `transform` only, never `font-size` or `width` (reflow every frame, text shimmer).
- Measure with transforms cleared; `getBoundingClientRect` on a scaled element returns the scaled size.
- If the name is measured before the web font arrives, the end logo lands too long/short: refit after `document.fonts`.
- `scroll-behavior:smooth` on `html` fights programmatic scroll in the preview loop; keep it `auto`.
- Give the page enough content below (at least one screen past `dist`), or the glide never completes on short pages.

**Weight:** ~2 KB of JS, no libraries; one photo below the fold. GPU: one composited text layer.
