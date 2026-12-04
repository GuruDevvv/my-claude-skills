# 11 · Rotating word

**What it is:** one word of the headline sits in a coloured, slightly tilted pill. Every couple of seconds the word rolls up like a slot-machine reel to the next one, the pill re-sizes to the new word, takes its colour and gives a small wobble, and the product card next to the headline switches to the matching offer.

**Use for:** products with several audiences or use cases, shops with a few hero lines, studios and agencies listing what they make, courses, playful consumer brands. **Avoid for:** luxury, legal, medical and finance pages; headlines that must read in one glance in an ad or screenshot; more than 5 words.

**Fits directions:** playful, type-led, tool/product (with a grotesk and a flat pill), editorial (serif italic in the pill, muted colours).

**Build:**
1. Put the rotating word on its own line (`Grow your own / [pill] / on any balcony.`) so the pill's width change never reflows other words. If it must sit mid-line, align the line left and keep words within ±40 % length.
2. Markup: `<h1>` = visually hidden full sentence listing all words + the visible lines `aria-hidden`. The pill holds a `.reel` column; in HTML it contains only the first word, so the page reads right with no script.
3. JS fills the reel with every word plus a copy of the first. Item height = `1.08em`, pill `height:1.08em; overflow:hidden; border-radius:.24em; transform:rotate(-2deg)`.
4. Measure each word's `offsetWidth` (ignores the tilt) after `document.fonts.load()` of the pill's exact face (here Fraunces italic 600), race 1.5 s. Re-measure on resize.
5. Each step (hold 2.3 s): `reel.style.transform = translateY(-i × 1.08em)` — use `em`, not measured px, or rounding drifts by a pixel per word; pill `width` to the measured width; both `0.55 s cubic-bezier(.65,0,.35,1)`. Pill `background-color` transitions 0.45 s. Wobble: keyframes rotate −2° → +1° & scale 1.03 → −2°, 0.6 s with an overshoot curve.
6. After landing on the copy of the first word, wait for the roll to end, drop the transition, jump to `translateY(0)`, force a reflow — the loop is seamless.
7. The colour also lives in a `--c` variable on `<html>`, so the button's under-shadow, the card art and the progress dots follow the word.
8. Card swap: text fields fade out 220 ms, change, fade back; the fruit icons pop (scale .6 → 1 with overshoot).
9. One timer; paused by a Pause button (WCAG 2.2.2), a hidden tab, or the pill leaving the screen. `?preview` needs nothing extra.

**Phone:** headline `min(11.6vw, 8.4vh)` so "Grow your own" stays on one line and the longest word fits the width; buttons share a row (52 px); the card drops its picture and shows three facts in a row under the fold.

**Reduced motion:** the reel stays on the first word, no rolling, no wobble, no card swap; the Pause button is hidden.

**Pitfalls:**
- Measuring before the web font arrives: widths come from the fallback font and the pill clips the word. Measure after `fonts.load`, and again on resize.
- `getBoundingClientRect` of an element inside a rotated parent returns the rotated box (a few px wider) — use `offsetWidth`.
- Entrance animations that set `transform:none` overwrite a tilt on the same element; tilt an inner element or skip the entrance on it.
- Very different word lengths make the line jump around; keep them close, or left-align the whole headline.
- Screen readers hear every change if the reel is live — keep it `aria-hidden` and give the full sentence once.

**Weight:** ~3 KB of JS, CSS transitions only, no canvas or GPU work.
