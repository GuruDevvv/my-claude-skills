# 30 · Hand-drawn annotations

**What it is:** a pen marks up the first screen by itself, one stroke after another: a double underline under the key word, a loose oval round a phrase, a curved arrow from a margin note, a highlighter swipe in the copy, ticks by the list, a star by the button — and here also a teacher's marks on a worksheet (ticks, a circled wrong answer, "watch the sign"). The marks hit the real words at every screen size.

**Use for:** education and tutoring, writing and feedback tools, notes and team products, editors and agencies that "mark up", friendly B2B explaining a method. **Avoid for:** luxury and serious finance/legal/medical, very dark pages (markers need paper), headlines that change often (every mark is tied to a word).

**Fits directions:** playful, crafted, editorial (on paper tones), tool/product (with a product screenshot to mark).

**Build:**
1. Text is plain HTML; the words to mark are `<span class="t" id>` (inline-block for headline words, inline for wrapping copy). One absolutely positioned `<svg>` covers the hero, `mix-blend-mode:multiply` on the whole SVG (blend modes on paths inside an SVG only blend with the SVG itself).
2. After `document.fonts.load()` of every face involved + `document.fonts.ready` (race 1.5 s), read each target's `getBoundingClientRect()` relative to the hero and build path `d` strings:
   - underline: quadratic from `left−4` to `right+6` at `top + 0.9·height`, mid-point +4 px, ±2–3 px jitter; second line 8 px lower, inset 10 px;
   - oval: 46-point polyline, 1.12 turns from −2.3 rad, radius grows 4 % along the way (the start and end don't meet — that is what makes it hand-made);
   - arrow: quadratic with the control point pushed sideways by `bend × distance × .25`, head = two 13 px strokes at ±148° from the end tangent;
   - tick: three points; star: 5-point star polygon; highlight: one straight stroke per line box (`getClientRects()`), width 62 % of the line height, `linecap: butt`, yellow.
3. Seeded random (mulberry32, SEED) for the jitter: the hand is the same on every load and on every resize.
4. Drawing: `stroke-dasharray = stroke-dashoffset = getTotalLength()+2`, then transition the offset to 0. Long marks 520 ms, short ones 45 % of that; the next mark starts `120 ms + 22 %` of the previous duration later (short ones 66 ms) — total ~3 s. Margin notes (HTML, serif italic, rotated −3…−5°) fade in at 70 % of their arrow.
5. Pen: one colour (here green — the "green pen" of positive marking), `stroke-width` 3.2 / 2.4, round caps and joins.
6. Resize and late font loads redraw instantly (no animation); a "Mark again" button replays. `?preview` replays every 8.5 s.

**Phone:** notes that would hang off the side are hidden (`.note.wide`), the highlighter splits per wrapped line, the main button goes full width, the worksheet moves under the buttons with its header stacked.

**Reduced motion:** all marks are drawn at once in their final state, the notes are shown, the replay button is hidden.

**Pitfalls:**
- Measuring before the body font arrives: the highlight lands half a word off. Wait for every face, and redraw on `loadingdone`.
- A wrapped inline span gives one giant bounding box — use `getClientRects()` for anything that can wrap.
- Positions are pixels: recompute on resize, never store them in CSS.
- Underline at the span's bottom sits between lines and collides with the next mark; anchor it to the baseline area (~90 % of a 1.0 line box).
- Too many marks reads as a mess; 8–12 in ~3 s, one colour plus the highlighter.

**Weight:** ~4 KB of JS, one inline SVG of ~20 paths, no libraries, no images.
