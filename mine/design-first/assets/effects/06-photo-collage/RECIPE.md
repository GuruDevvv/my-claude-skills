# 06 · Scattered photo collage

**What it is:** bordered prints lie scattered and slightly rotated around the headline, like photos on a table. On load they fly in from off-screen one by one and land with a small bounce; they drift with the cursor at different depths; a hovered print lifts, straightens and comes to the front.

**Use for:** film labs, photographers, travel zines, photo festivals, wedding/event studios, anything with a strong archive of real pictures. **Avoid for:** SaaS and data products, brands with no good photography (stock ruins it), pages where the hero must load instantly on weak phones with 8+ heavy images.

**Fits directions:** editorial, playful, warm/analog, dark cinematic (prints on a dark table).

**Build:**
1. Hero is `position:relative; overflow:hidden; min-height:100svh`. Copy block centred with `z-index` above the collage layer; collage is an absolute `inset:0` stage with `pointer-events:none`, each print `pointer-events:auto`.
2. Describe prints as data: `{x, y}` centre in % of the hero, width in px, rotation −7°…+6°, parallax depth 0.25–0.95, landing order. Desktop 6–7 items (incl. one film strip or ticket for texture), phone 4. Set order by hand, not by grid: alternating sides reads livelier.
3. Each print = three nested layers: `.print` (position, translate −50%) → `.float` (parallax transform from JS) → `.card` (rotation, landing, hover). Separate layers so the transforms never fight.
4. Card: white paper `#fbf7ee`, padding 12px with a 3× bottom margin for the caption (serif italic 16px + mono frame number 11px), a translucent tape strip, three-layer soft shadow.
5. Landing with Web Animations on `.card`: start = direction from hero centre to the final spot × 0.75 of the hero diagonal (bent ±0.45 sideways), rotation + ±28–58°, scale 1.6, opacity 0. Keyframes: opacity 1 at 18%; arrive at 68% with scale 0.955 and −1.6° overshoot; 84% scale 1.018, −3px; 100% rest. Duration 1050 ms, easing `cubic-bezier(.16,.84,.3,1)`, stagger 130 ms, first delay 220 ms, `fill:'backwards'`.
6. `onfinish → animation.cancel()` so the CSS `transform: rotate(var(--r))` takes over again, otherwise hover cannot move the card.
7. Copy fades up (opacity + 14px, 0.9 s) after ~70% of the prints have started.
8. Parallax: pointer → −1..1, lerp 0.07 per frame, `translate3d(-mx*depth*26px, -my*depth*18px)`. rAF only while the hero is visible and the tab is shown.
9. Hover: `translateY(-12px) rotate(0) scale(1.07)`, bigger shadow, `z-index` up, transition 0.55 s `cubic-bezier(.2,.9,.25,1.25)` (slight spring). Tap toggles the same state on touch.
10. `?preview`: a fake cursor follows a Lissajous path, drives the parallax and lifts the nearest print within 0.55× its width; landing replays every 8 s.

**Phone:** below 768px 4 prints of ~145px, two above and two below the copy, nothing over the text; padding 7px, captions 12px, frame numbers hidden, parallax 8px. Shorten the eyebrow so it fits one line.

**Reduced motion:** no landing, no parallax, no hover transition; prints sit in their final places and the copy is visible at once.

**Pitfalls:**
- The headline must not run under a print: check the contrast at 1440 (one-line h1 at 130px collides with side prints, force a line break).
- Keep landing on `transform`/`opacity` only; animating `box-shadow` or `filter` on 7 large images drops frames.
- Images that are still decoding fly in empty: use compressed `.webp` (40–130 KB each) and `decoding="async"`; start after `document.fonts.ready`.
- Prints near the bottom edge get cut on short laptop screens (768–800 px tall): keep centres ≤ 84% and test 1440×800.
- Repeating the same photo next to itself looks cheap; a film strip may reuse frames from the roll if they are cropped differently.

**Weight:** ~3 KB of JS, no libraries; 6 webp images ≈ 490 KB; GPU: light (7 composited layers).
