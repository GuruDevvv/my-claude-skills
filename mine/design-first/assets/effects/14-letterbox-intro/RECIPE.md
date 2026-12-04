# 14 · Letterbox cinematic intro

**What it is:** the page opens almost black: only a thin horizontal slit of the hero shot (6 % of the height) shows between two black bars, with spaced-out mono credits on the bars ("… presents", the release date). The bars then slide away up and down while the photo pulls back from scale 1.28 to 1.08 like a camera dolly, and the billing rises in turn: "a film by", the giant title, the cast, the buttons, a review quote with the date. A running timecode sits in the nav.

**Use for:** films, series and festivals, car and travel launches, premium products with one strong wide shot, photographers' portfolios. **Avoid for:** shops, tools and anything people visit daily; pages without a photo whose middle band reads on its own (a face cut at the eyes looks like a mistake, not cinema).

**Fits directions:** dark cinematic, type-led, editorial, luxury.

**Build:**
1. `<html class="js">` from an inline head script. The bar layer exists only under `.js` (`display:none` otherwise), so without script the finished hero is shown.
2. Two bars, each `position:absolute; height:50%; background:#050506`, top one `transform-origin:50% 0`, bottom one `50% 100%`. CSS starts them at `scaleY(.94)` → together they leave a 6 % slit, so the slit is there on the first paint, before JS.
3. Credits on the bars: mono 12px, `letter-spacing:.42em`, placed 18px outside the slit edge (`bottom: calc(53% + 18px)` / `top: calc(53% + 18px)`); they fade in from `.6em` tracking in 700 ms.
4. Wait for the hero image `decode()` (cap 2.2 s), hold 800 ms, then open: bars `scaleY(.94) → 0`, 1400 ms, `cubic-bezier(.65,0,.35,1)` (≈ power3.inOut). Photo `scale(1.28) → 1.08`, 2000 ms, `cubic-bezier(.33,0,.15,1)`. Credits leave ±40px with fade in 500 ms.
5. At 55 % of the open the hero gets `.go`: "a film by" (0 ms), title words (120 / 220 ms, from `translateY(30%)` + `blur(8px)`), nav (300 ms), cast (420), buttons (560), quote (720); each 0.9 s opacity + 1.1 s transform `cubic-bezier(.16,1,.3,1)`.
6. Title size by width AND height: `clamp(58px, min(12.2vw, 20svh), 236px)`, two lines at `line-height:.84`; second word in the accent colour (not an outline: `-webkit-text-stroke` on a variable font draws the overlapping contours inside the letters).
7. Timecode `01:mm:ss:ff` at 24 fps in rAF, stopped when the hero is off-screen or the tab hidden.
8. Failsafe: `.js .bars:not(.live)` and the hidden copy get a `0s 3.2s forwards` animation to hidden/visible. Real site: play once per session; a small "Replay opening" link stays. `?preview` replays every 7.5 s.

**Phone:** focal point moves to the neon sign (`object-position:70% 52%`), title stacks at `clamp(46px,14.6vw,64px)`, buttons full width, the quote drops under the buttons as a compact line (stars + source, then the line), the release date line hides, credits tracking drops to `.24em`. The 6 % slit is narrow on a tall screen — pick a shot whose middle band holds the subject.

**Reduced motion:** no bars, no zoom; the photo sits at 1.08 and all billing is visible.

**Pitfalls:**
- Choose the shot for the slit: the horizon or the subject must sit in the middle 6 %, or the held frame is just a stripe of sky.
- Animate `transform: scaleY` on the bars, not `height` — height animates layout on every frame and stutters on phones.
- Don't start the open before the image is decoded, or the bars reveal a blank frame.
- A blur-in on huge text is expensive; keep it to the 2 title words and ≤ 8px.
- Keep the whole intro under ~2.5 s and play it once per session.

**Weight:** ~2.5 KB of JS, no libraries; one 96 KB webp photo; GPU: two bar layers + one image scale for 2 s.
