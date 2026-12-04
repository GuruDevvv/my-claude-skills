# 07 · Video inside text

**What it is:** one giant word fills the first screen and works as a window: a muted film plays only inside its letters. On load the footage "floods" the letters from the bottom up behind a thin bright wave line, and the film drifts a little with the cursor, so the word feels like glass held over the scene.

**Use for:** outdoor and travel, sport, surf and swim clubs, festivals, music releases, any brand with real footage and one strong word (a place, a feeling, a verb). **Avoid for:** long headlines (it needs 3–6 letters), tools and dashboards, brands without good footage, light thin fonts (the film disappears in hairlines).

**Fits directions:** type-led, dark cinematic (on a pale ground it is even stronger), editorial, playful (with a bright film).

**Build:**
1. Markup: `<h1>` = visually hidden full sentence + the visible word as a `<span>` (`aria-hidden`), plus an absolutely positioned `<canvas>`. The `<video muted loop playsinline preload="auto" poster>` sits in the page at 2×2 px, opacity 0 (not `display:none`, or some browsers stop decoding).
2. No-JS / first paint: the span itself shows the poster through the letters with `background: url(poster) / cover; background-clip: text; -webkit-text-fill-color: transparent`. Video can't be clipped this way, the poster can.
3. Fit: measure each glyph with `ctx.measureText` at 100 px; word width = sum of advances + tracking × (n−1) (tracking −0.055 em). Font size = `min(availW / w100 × 100, availH / ((ascent+descent)/100 × stretch))`. `availH` = the flex row left between the top and bottom bands, so the word never pushes the button below the fold.
4. Vertical stretch: draw with `ctx.scale(1, k)` around the baseline (k = 1.3 desktop, 2.2 phone) — taller letters show more film; keep round-letter overshoot (`actualBoundingBoxDescent` + 1.5 px) in the canvas box or C and O get flat bottoms.
5. Each frame: `source-over` fill the glyphs in black → `globalCompositeOperation = 'source-in'` → `drawImage(video)` cover-fit at 108 % with a focal point (here 62 % / 60 %, the boat and the bright sky) and a cursor offset of ±3.5 % of the box, eased at 0.06 per frame.
6. Flood intro: `source-atop` fill the area above the water line with ink, line rises over 1.7 s (`easeOutCubic`), plus a 20 px warm gradient band with a sine edge (`sin(x/38 + t/180) × 4`).
7. Canvas at `devicePixelRatio` capped at 2; one rAF loop that stops when nothing moves; video plays only if not user-paused, tab visible and hero on screen (IntersectionObserver). A visible Pause button (WCAG 2.2.2).
8. `?preview`: the cursor is simulated with two slow sines and the flood replays every 8 s.

**Phone:** stretch 2.2 so the word stands tall; copy moves under the word, buttons share a row (50 px), the three facts sit on a ruled row. The deck-cam chip keeps only the timecode.

**Reduced motion:** the film does not start (Pause shows Play), no flood, no drift — the letters hold the poster frame. The visitor can still press Play.

**Pitfalls:**
- `strokeText` on a variable font shows the overlapping contours inside letters (D, O get stray lines) — don't outline the glyphs.
- Canvas text uses the web font only once it is loaded: `document.fonts.load('800 100px Inter')` with a 1.5 s race, then fit; otherwise the word is measured in the fallback font.
- `background-clip:text` with a video element does not exist; `mix-blend-mode` tricks only work on pure white or black grounds.
- Dark footage on a dark ground disappears; put the word on a pale or mid-tone page, or brighten the film.
- Don't redraw at 60 fps while the film is paused — stop the loop, the GPU cost is the whole effect.

**Weight:** ~4 KB of JS, Canvas 2D; the cost is the footage (here 1.1 MB, 720p H.264, 16 s, no audio).
