# 13 · Interactive grid background

**What it is:** a dark first screen tiled with small square cells. Cells under the cursor light up in the accent colour and fade out behind it like a comet trail; the hottest cells warm towards peach and get a thin outline. A soft dark pool behind the headline keeps the copy readable wherever the light goes.

**Use for:** developer tools, infrastructure and APIs, security, data platforms, technical startups, hackathons and dev conferences. **Avoid for:** warm consumer brands, food, wellness, kids, luxury; phone-first audiences (on touch it only reacts to a finger drag, so most of the charm is lost there).

**Fits directions:** dark technical, tool/product, brutalist-mono, neon/cyber (swap the accent).

**Build:**
1. Hero `position:relative; min-height:100svh; overflow:hidden; isolation:isolate`. The **dim base grid is CSS**: a 44×44 SVG data-URI pattern (40×40 rect, `rx 3`, white at 3.5%) as `background-image`, so the grid is there with scripts off. A full-size `<canvas>` (`z-index:-2`) paints only the lit cells on the same 44px pitch.
2. Over it a vignette (`z-index:-1`): `radial-gradient(52% 46% at 50% 48%, bg .92 → .72 at 45% → 0)` plus dark bands at the top (nav) and bottom (metrics).
3. Trail: keep the last 25 pointer positions with timestamps. Each cell's brightness = max over points of `exp(-d² / 2R²) × exp(-age × 3)`, R = 74px. Only loop cells inside the trail's bounding box + 2.6R.
4. Paint: skip under .02; alpha `min(.65, v × .75)`; colour lerps from ember `rgb(255,92,30)` to `rgb(255,178,128)` by v²; v > .72 adds a 1px peach outline. Cells are rounded rects with a 4px gap.
5. The rAF loop runs only while some point is above 1% weight — it stops by itself when the cursor rests. Canvas DPR capped at 2. Pause on `visibilitychange` and when the hero leaves the screen.
6. Input: `pointermove` + `pointerdown`, plus passive `touchmove` so a finger drag lights cells on phones.
7. On load a fake cursor sweeps once (2.2 s, smoothstep, a low arc from left to right) so visitors see the grid is alive before they move the mouse; any real pointer cancels it.
8. Copy: mono headline `min(6vw, 9.4svh, 92px)` with the accent on the second half, a light primary button and a terminal-style button that copies the install command. A metrics row at the bottom (mono, tabular numbers); one counter ticks ~5×/s.
9. `?preview`: the fake cursor follows a Lissajous path (`x = .5 + .42 sin(.9t)`, `y = .5 + .36 sin(1.55t + .6)` of the hero) forever; real input is ignored.

**Phone:** headline `min(11vw, 7svh, 46px)`, buttons full width, metrics 2×2, the vignette becomes a taller ellipse; the trail follows a finger drag.

**Reduced motion:** the script returns before the canvas starts: only the static dim CSS grid, no glow, no ticking counter.

**Pitfalls:**
- Redrawing the whole canvas every frame forever burns battery: stop the loop when the trail has faded.
- The CSS grid and the canvas must share the pitch and origin, or lit cells sit between the dim ones.
- Glow under the headline kills contrast: the vignette must be strong (≥ .7) under the copy.
- `devicePixelRatio` 3 on phones makes a huge canvas: cap at 2.
- Remember `pointer-events:none` on the copy wrapper (and `auto` on its buttons) or the trail stops at the text.

**Weight:** ~2.5 KB of JS, no images; GPU light-medium (one canvas, Canvas 2D).
