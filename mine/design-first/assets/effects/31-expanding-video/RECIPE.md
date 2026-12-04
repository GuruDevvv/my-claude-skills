# 31 · Expanding video on scroll

**What it is:** the first screen is calm and typographic: two big words with a small rounded window between them, and a quiet film playing inside it. As the visitor scrolls through the pinned hero the window grows to fill the screen, its corners square off, the film inside pulls back from scale 1.25 to 1, the words slide apart and fade, the nav turns light, and once the film fills the screen a tag, a headline and a player bar rise from the bottom.

**Use for:** real estate and architecture, hotels and retreats, film and documentary launches, products with real footage, venues. **Avoid for:** pages that must show the product at full size immediately (shops), audiences on slow phones if the film is real video over 4 MB, content-heavy sites where scroll-jacking feels like a trap.

**Fits directions:** editorial, quiet/minimal, light natural (moss + serif here), dark cinematic (dark page, light window).

**Build:**
1. Pinned section: `.js .pin{height:260svh}` (without JS it is one screen and nothing is pinned), inner `position:sticky; top:0; height:100svh; overflow:hidden`. Progress `p = clamp(−rect.top / (pinHeight − innerHeight))`, lerped `cur += (p − cur) × .14` per frame.
2. The window is a full-screen layer clipped down: `clip-path: inset(iy ix round r)` with `ix = (W − ww)/2 × (1 − e)`, `iy = (H − wh)/2 × (1 − e)`, `r = 18 × (1 − e)`, `e = easeInOutCubic(p / .72)`. Start size `--ww/--wh` 360×232 desktop, 300×196 tablet, 250×164 phone. The same CSS `inset()` with `calc(50% − var(--wh)/2)` is the no-JS state.
3. Inner film `scale(1.25 − .25e)` so the pull-back happens while it grows. Animate only `clip-path` and `transform` — never `width/height`.
4. Words: the headline is one `<h1>` flex row with `gap: calc(var(--ww) + 56px)` so the two words sit either side of the window in real layout. They move `translateX(∓W·.32·e)` (phone: `translateY(∓H·.45·e)`, stacked above/below the window) and fade `1 − 1.7e`; kicker and caption fade `1 − 3e`.
5. End state: past `p > .8` a class turns on a CSS transition (opacity .5 s, `translateY(24px) → 0` .7 s `cubic-bezier(.16,1,.3,1)`), with its own dark bottom gradient; nav switches to light text when `e > .55`. Its links leave the tab order while hidden.
6. The film here is made from three stills: each fades in, pushes in `scale(1 → 1.1)` and fades out on a 12 s CSS loop (4 s per shot, ~0.7 s crossfades), plus a soft-light light sweep. With real footage use `<video muted playsinline loop autoplay preload="metadata" poster>` ≤ 4 MB. The player bar shows time and chapter from the same 12 s clock.
7. Pause the film (`animation-play-state`) and rAF when the hero is off-screen or the tab hidden. `?preview`: no scroll; `p` runs grow 3.2 s → hold 2 s → shrink 2 s → rest 0.8 s.

**Phone:** words stack above and below the window, the second button and the kicker's place name hide; at ≤ 700px tall the window shrinks to 210×136 and the caption hides. End state: headline 34–44px, player full width.

**Reduced motion:** no pin (section is one screen), no film loop, no expansion: the start composition stays as a still.

**Pitfalls:**
- `clip-path` with a rounded inset is cheap only on its own layer (`will-change: clip-path`); animating `width/height/border-radius` re-lays out the page every frame.
- Text over the expanded film has no measurable contrast unless the overlay carries its own gradient; a scroll-tied opacity also leaves the copy half-faded for any frame a screenshot or a slow visitor lands on, so switch the end state with a class.
- Keep the scroll length ≤ 2.6 screens; longer feels like the page is stuck.
- iOS address bar resizes `vh` mid-scroll: use `svh` for the sticky height and measure W/H on resize only.
- Autoplay needs `muted` + `playsinline`; give the video a poster so the small window is never black.

**Weight:** ~3 KB of JS, no libraries; three webp stills (277 + 122 + 103 KB) instead of a video. GPU: one clipped layer and one transform while scrolling.
