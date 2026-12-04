# 24 · Live data hero

**What it is:** the first screen shows the product's numbers changing in front of the visitor. A big odometer counter rolls its digits six times a second (carries roll the higher digits forward), a red LIVE badge sits next to a ticking clock, a dark 60-second chart slides left as each new point arrives with a glowing marker on the latest value, and a small list of live readings scrolls slowly.

**Use for:** fintech and payments, energy and utilities, logistics and fleets, marketplaces, climate and impact products, any SaaS whose proof is a number that moves. **Avoid for:** products without a real-time story (fake live numbers erode trust once noticed), calm luxury and wellness brands, pages where the number is small or embarrassing.

**Fits directions:** editorial-technical (condensed display + mono), dark technical (all-dark panel), tool/product, newsroom/data-journalism.

**Build:**
1. Two columns. Left: LIVE badge + place + clock (mono), condensed uppercase headline `min(6.4vw, 10svh, 112px)`, a rule, the counter label row, the odometer `min(5.4vw, 8.6svh, 92px)`, lede, 2 buttons. Right: dark chart card, then 3 small cards (two stats + a scrolling list).
2. **The HTML holds plain finished numbers** (`48,213,906.4`, a static chart path, a clock time). JS swaps the counter text for digit columns, so without scripts everything still reads.
3. Odometer: one `.col` per digit (`height:1em; overflow:hidden; width:.6em`) with a strip of `0–9 0–9`; separators are `.sep` boxes with the same `height/line-height:1em`, the row `align-items:flex-start`. Digit d → `translateY(-d em)`, transition 0.12 s `cubic-bezier(.3,.7,.4,1)`. Roll forward only: if the new digit is smaller, move to `d+10` (second half of the strip), then after 140 ms snap to `d` with `transition:none`. Keep a visually hidden text copy for screen readers.
4. Data: `setInterval` every 1000/6 ms adds `rate × dt × (0.85…1.15)`. Never update the DOM faster than ~10×/s. Monospaced, `tabular-nums` everywhere, so nothing jumps.
5. Chart: an SVG `viewBox 0 0 600 100`, `preserveAspectRatio:none`, 61 points 10 units apart, line with `vector-effect:non-scaling-stroke` + gradient area. Once a second: shift the series, redraw the path with every point one step to the right, set the group to `translateX(0)` with no transition, reflow, then transition to `translateX(-10px)` over 1 s linear (px on an SVG group = viewBox units). The newest point lands exactly on the right edge.
6. Marker: an HTML dot at the right edge (the SVG is inset 26px so the dot isn't clipped), `top` = the newest value in %, `transition: top 1s linear` to match the slide; a glow (`box-shadow 0 0 18px`) and a light value pill.
7. Clock and stat refresh once a second; the district list is a duplicated `<ul>` under a top/bottom fade mask, `translateY(-50%)` over 24 s linear infinite; its values nudge every 2 s.
8. Pause the interval when the tab is hidden or the counter is off-screen; pause the CSS loops with a class.
9. `?preview` needs nothing extra — the hero is already live on its own.

**Phone:** one column: headline, counter (`min(9.6vw, 7svh, 44px)`), lede and full-width buttons on the first screen; the chart (150px) and a 2-column card grid follow below.

**Reduced motion:** the script only sets the real time once; numbers, chart and list stay static, no rolling, no blinking.

**Pitfalls:**
- Inline-block columns with `overflow:hidden` take their baseline from the bottom edge, so commas sit lower than digits — use a flex row and give separators the same 1em box.
- The last two digits change every tick and are always mid-roll: keep the roll short (≤ 0.12 s) or the number becomes unreadable.
- A marker inside a `preserveAspectRatio="none"` SVG becomes an oval: draw it in HTML on top.
- Percent transforms on SVG groups resolve inconsistently between engines; px in viewBox units are safe.
- Live numbers must be plausible and labelled; an obviously random counter cheapens the page.

**Weight:** ~3 KB of JS, no images; GPU light (one small sliding SVG, a CSS-scrolled list).
