# 10 · Typewriter headline

**What it is:** the end of the headline types itself letter by letter behind a caret, holds, backspaces only the words that differ and types the next ending. A product block under it (here a terminal of an agent) mirrors the typed phrase live and then "runs" it, so every ending gets its own proof.

**Use for:** AI tools, dev products, assistants, copywriting and agency sites, anything that does several distinct jobs. **Avoid for:** luxury, editorial or calm brands; legal/medical pages; a headline that must be read at a glance in ads or screenshots.

**Fits directions:** tool/product, type-led, editorial (with a serif italic ending), playful.

**Build:**
1. Markup: `<h1>` = visually hidden full sentence (`.sr`, all endings joined) + the visible static part and the typed part, both `aria-hidden="true"`, the typed span also `aria-live="off"`.
2. Reserve the space: the typed span is `display:grid`; every ending is rendered as an invisible `.ghost` span in the same cell (`grid-area:1/1`), plus the live text on top. The box is as wide and as tall as the longest ending at every breakpoint, so nothing below ever moves. Add `padding-right:.12em` for the caret.
3. Load state: the first ending is already shown in full and the product block is filled. Typing starts after the first hold. A crawler, a screenshot and an impatient visitor see a complete sentence.
4. Typing delay per char: `62 ± 24 ms`, `+40` before a space, `+260` after `.`/`,`, 6 % chance of a 200–470 ms hesitation, 18 % chance of a burst at ×0.45. Floor 18 ms.
5. Hold ~3.6 s (the product block runs inside it). Erase: highlight the tail that will go (`background: accent at 13 %`), wait 260 ms, then backspace at `34 ± 8 ms`. Only erase back to the common whole-word prefix with the next ending ("write the missing tests." → "write the release notes." keeps "write the "). Gap 420 ms.
6. Caret: inline block `0.055em × 0.82em` in the accent colour; blinks with `steps(1)` at 1.05 s while idle, solid while typing or erasing (`.busy`).
7. Product block: a fixed number of rows and fixed height. Row 1 echoes the typed text as a command with a block cursor; the other rows fade in with 230–390 ms stagger after the phrase is complete, a progress bar fills, a chip goes Waiting → Running → Done. Previous rows stay at 22 % opacity while the next phrase types, so the block is never empty.
8. One pausable timer chain (single `setTimeout` with remaining-time bookkeeping): paused when the tab is hidden, the headline is off-screen (IntersectionObserver) or the visitor presses Pause (WCAG 2.2.2: anything moving longer than 5 s needs a pause control).
9. `?preview` needs nothing extra: the loop runs on its own.

**Phone:** headline 46px, the ghosts reserve two lines for the longest ending; copy and buttons sit between headline and product block; terminal 12px mono, fixed 180px body, path shortened, helper line under the block hidden. Buttons ≥48px, Pause ≥44px.

**Reduced motion:** no typing, no caret, no stagger. The first ending is shown in full with the product block finished; the Pause button is hidden.

**Pitfalls:**
- Not reserving the width/height: the line wraps mid-typing and the whole page below jumps on every letter. Ghost spans fix it at all widths; a fixed `min-height` does not.
- Web font swap: ghosts measured in the fallback font change size when the font arrives. Use the same `font-family` on ghosts and live text (they share the cell, so it re-flows once, not per letter).
- Screen readers hearing every letter: keep the animated span `aria-hidden` and put the full sentence in a visually hidden node inside the `<h1>`.
- Endings of very different length look restless; keep them within ±30 % and 4–5 of them. Shared prefixes make the loop feel smart and shorter.
- Several independent `setTimeout` chains drift and fight when paused; drive everything from one scheduler.

**Weight:** ~3 KB of JS, no libraries, no GPU work; the cost is one web font for the italic ending.
