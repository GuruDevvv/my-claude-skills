# 05 · Curtain reveal intro

**What it is:** the page opens behind two velvet drapes and a scalloped valance; a small plaque in the middle shows the logo and a 000→100 % counter tied to the hero photo loading. At 100 the plaque fades, the drapes slide apart while squeezing toward their outer edges (the folds bunch up like real fabric), the valance lifts, the photo settles from scale 1.14 to 1 and the headline lines and booking bar rise into place.

**Use for:** supper clubs, theatres and cabaret, hotels and restaurants with an evening story, premium launches, wedding venues. **Avoid for:** tools and SaaS, news and shops where people come back many times a day, anything where a 2-second wait before content feels like a toll.

**Fits directions:** dark cinematic, warm/analog, editorial with a theatrical mood, luxury.

**Build:**
1. `<html class="js">` set by an inline script in `<head>`. The curtain layer is `display:none` by default and `display:block` only under `.js`, so with no script the hero is simply there.
2. Curtain = `position:absolute; inset:0; z-index:20; pointer-events:none` holding two drapes (each `width:50.5%`, left/right), a valance (`height:clamp(64px,11vh,110px)`) and a centred plaque.
3. Velvet without images: `repeating-linear-gradient(90deg, #3A0910 0, #6E1420 22px, #9B2232 38px, #6E1420 52px, #5A0F19 64px, #3A0910 78px)` under a vertical shade (`.65 → 0 at 22 %`, `0 at 72 % → .7`). Inner edge: `inset ±18px 0 24px -8px` shadow. Hem: a 16px gold fringe from two gradients. Phone: halve every fold stop (39px period).
4. Valance scallops: `mask: radial-gradient(42px 26px at 50% 100%, transparent 98%, #000) 0 0/84px 100% repeat-x` and a 3px gold cord 24px above the bottom.
5. Counter: rAF, `shown = round((1 − (1 − k)²) × 100)` with `k = elapsed / 1100 ms`, held at 92 % until `img.decode()` resolves (cap 2.6 s). Bar = `scaleX(shown/100)`.
6. Open at 100 (Web Animations): plaque fades and rises 6 % in 260 ms; 180 ms later drapes `translateX(∓42%) scaleX(.38)` with `transform-origin` on their outer edge, 900 ms, `cubic-bezier(.77,0,.175,1)` (power4.inOut); valance `translateY(−115%)`, 700 ms, delay 320 ms; photo `scale(1.14) → 1`, 1900 ms, `cubic-bezier(.16,1,.3,1)`.
7. At ~45 % of the drape move the hero gets `.go`: headline lines (each in an `overflow:hidden` line box with `padding-bottom:.16em` so descenders survive) rise from `translateY(108%)` in 1 s, 90 ms stagger; kicker, lede and booking bar fade up 16px with 250/420/550 ms delays. After the move the curtain gets `visibility:hidden`.
8. Failsafes: `.js .curtain:not(.live)` and the hidden copy get a `0s 3.4s forwards` animation to visible/hidden, so a dead script never leaves a closed curtain.
9. `ONCE_PER_SESSION = true` on a real site (sessionStorage); a small "Replay curtain" button sits in the hero foot. `?preview` replays every 7.5 s while the hero is visible.

**Phone:** booking bar becomes a 2×2 grid (evening + guests, seating full width, button full width 50px), tonight's line hidden, finer folds, smaller plaque padding, the floor gradient reaches 78 %. Below 700px tall on desktop the lede hides so headline + bar stay above the fold.

**Reduced motion:** no curtain at all; the hero, headline and booking bar are shown in their final state, the Replay button is hidden.

**Pitfalls:**
- Don't block on `load`: a slow photo would keep the curtain shut. Cap the wait (2.6 s) and open anyway.
- Line masks clip italic descenders ("g", "q") unless the line box has bottom padding with an equal negative margin.
- The drape inner edges meet at the centre: a gold trim there cuts through the logo. Put the logo on its own plaque.
- Squeezing with `scaleX` also squeezes the fringe and shadows; that is the "gathering" look, but keep the shadow inset small or it smears.
- Total intro (counter + open) must stay ≤ 2.2 s, or returning visitors learn to hate it; use the session flag.

**Weight:** ~3 KB of JS, no libraries, no images for the curtain (pure gradients); one hero photo (59 KB webp). GPU: three transformed layers for under a second.
