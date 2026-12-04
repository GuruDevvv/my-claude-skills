# 19 · Choose-your-path hero

**What it is:** the first screen asks one question and splits on a slanted seam into two answers, each with its own photo, one huge word and a button. Pointing at one side tilts the seam towards the other; picking it sweeps that photo over the whole screen and a headline, perks and a booking bar written only for that choice rise line by line. The choice is remembered, and a "Change direction" button brings the question back.

**Use for:** two audiences or two products with different next steps (buyers / sellers, B2B / B2C, rent / buy), travel with two destinations or seasons, schools with two tracks, services with "for me / for my team". **Avoid for:** three or more options, a single offer (a fake choice annoys), pages that must show prices or proof before any click, SEO-critical landings where half the copy is hidden until a click.

**Fits directions:** dark cinematic, bold type-led (condensed words), travel/editorial photo.

**Build:**
1. Two full-screen layers, both `position:absolute; inset:0`, cut by `clip-path: polygon()` driven by two variables on the hero: `--t` (seam x at the top) and `--b` (seam x at the bottom). Rest 55 % / 45 %; leaning ±4 %. `transition: clip-path .9s cubic-bezier(.76,0,.24,1)`.
2. The seam line is a third layer clipped to a 2px sliver with the same variables, so it moves exactly with the panels (an SVG line would jump, attributes do not transition). The "or" disc sits on the seam with `left: calc(var(--t) − (var(--t) − var(--b)) × .56)` at `top:56%`.
3. Lean: hovering a panel or focusing its button adds `.lean-north/.lean-south`: the seam moves, the leaned photo goes `scale(1.06 → 1.015)`, the other `brightness(.55) saturate(.7)`.
4. Pick: `.is-north` sets the chosen panel to an oversized polygon (`0 0, 130% 0, 120% 100%, 0 100%`) and the other to a zero-width polygon off the far edge, so one sweep covers the screen while the other is pushed out. Question, "or" and both doors fade out in .3 s.
5. Result block per path (both in the DOM, `visibility` toggled): headline lines in `overflow:hidden` masks, inner span `translateY(110%) → 0`, .8 s `cubic-bezier(.16,1,.3,1)`, delays .42 s / .5 s (after the sweep is half done); paragraph, chips, booking bar fade up 12px at .62 / .70 / .78 s. Write the two paths' copy differently: the perks and the booking bar's numbers must change too, or the choice does not feel real.
6. Memory: `localStorage` (wrapped in try/catch) stores the path; a returning visitor gets it instantly (transitions off for two frames) with "Change direction". Focus moves to "Change direction" after a pick and back to the first button after a reset.

**Phone:** the seam turns horizontal (top = north, bottom = south; `--t`/`--b` become the y at the left and right edge), words 64–88px, the "or" disc on the right edge, the result fills the screen bottom-up, booking fields go 2 × 2 with a full-width button, the paragraph hides below 720px tall.

**Reduced motion:** no sweep and no rising lines: the choice switches states at once; hover lean still works without animation.

**Pitfalls:**
- `clip-path` polygons only interpolate when both states have the same number of points; keep every state at 4 points.
- Text over the bright photo half: dim that photo (`brightness(.8)`) and put a soft dark radial behind the question, or it disappears on white walls and snow.
- Both answers hidden behind a click is bad for search: keep both paths' text in the HTML (not injected), and make the start state itself meaningful.
- Do not autoplay a choice for real visitors; only the gallery preview loops lean → pick → back.
- Hit-testing follows `clip-path`, so hover works per visible area — but the copy blocks on top need their own `pointerenter` to lean.

**Weight:** ~2 KB of JS, CSS clip-path only; two existing photos. GPU: two full-screen layers repainting during the .9 s sweep.
