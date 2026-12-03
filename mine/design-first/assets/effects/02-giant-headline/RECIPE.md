# 02 · Oversized typography

**What it is:** the headline is set so large that every line runs from one edge of the window to the other. On load the letters rise one by one out of a mask, then each line grows from 86 % to its exact full width and locks to the edges.

**Use for:** architecture and interior studios, design agencies, type foundries, portfolios, fashion and editorial launches: brands whose confidence is the message. **Avoid for:** long or wordy headlines, products that need a screenshot above the fold, dense SaaS pages, and anything that must be localised into long languages without rewriting the lines.

**Fits directions:** type-led, editorial, minimal/Swiss, dark cinematic (inverted colours), brutalist.

**Build:**
1. Write the headline as explicit lines, not wrapped text, and give each breakpoint its own set: here two lines of 13–14 characters on desktop and three lines (6 / 9 / 11) on phones. Uneven line lengths on the phone give a deliberate size cascade.
2. Markup: `<h1>` holds a visually hidden full sentence for screen readers plus an `aria-hidden` container. Each line is `.line` (`overflow:hidden`, the mask) > `.fit` (`inline-block`, `nowrap`) > one `.ch` `inline-block` span per character (`--i` = running index across all lines).
3. Fit: set every `.fit` to `font-size:1000px`, read all `offsetWidth`s, then write `fontSize = 1000 × (container − 2·pad) / width`. Batch writes and reads so it costs one layout. `offsetWidth` ignores transforms, so the intro scale never skews the result. `pad` = 12px desktop, 8px phone.
3a. **Height cap (mandatory).** Width-fit alone breaks on wide, low windows: at 2000×1050 two lines of Anton are ~580px tall and run below the fold. After the width fit, if the hero content is taller than the screen: (a) photos give up height, down to half (`aspect-ratio:auto` + explicit height); (b) if two lines still don't fit, put the headline on ONE line (a third line set, `single`) — it is still edge to edge and about half as tall; give the freed height back to the photos (up to +60 %) so no empty band opens; (c) only if even one line is too tall, shrink it. Measure the content as the sum of the hero's children, not `scrollHeight` (a `min-height:100svh` hero hides the free space). Checked at 1280×640, 1440×720/900, 2000×900/1050, 2560×1280.
4. Refit on `resize` and a `ResizeObserver` (rAF-throttled), and after the font is really in: `document.fonts.load('400 100px Anton')` then `document.fonts.ready`, raced against a 1.5 s timeout, plus `fonts` `loadingdone`. Hide the letters (`.pre`) until then so nobody sees the fallback font jump.
5. Type: a condensed heavy grotesk (Anton) packs more letters per line, so lines stay short in height; a wide face (Inter 800) needs fewer letters. Uppercase, `line-height:.8`, `padding-top:.075em` so the mask does not cut cap tops, letter-spacing −0.005em. Accent colour only on the final full stop.
6. Intro, in three classes: `.pre` → chars `translateY(1.12em)` (use em, not %: round glyphs overshoot the span box and would peek out) and `.fit` `scale(.86)` from `50% 100%`. `.play` → chars to 0, 900 ms `cubic-bezier(.16,1,.3,1)`, delay `--i × 45ms`. When the last letter is 70 % up → `.settle`: `.fit` to `scale(1)`, 1100 ms `cubic-bezier(.76,0,.24,1)`. Then clear all classes.
7. Small UI around it (nav, facts row, photo strip) fades in 8px with 150 ms steps; keep it quiet so the type stays the event.
8. A "Replay" text button (≥44px tall) restarts the intro; `?preview` hides it and replays every 7 s while the tab is visible and the headline is on screen (IntersectionObserver).

**Phone:** switch to the narrow line set and move the headline straight under the nav (`order`), copy and two equal buttons (48px) below it, the 3 project photos become a horizontal snap strip with `scroll-padding-inline` = gutter, facts become a 2×2 grid at the end.

**Reduced motion:** no `.pre` state, no transitions; the fitted headline is shown at once, Replay is hidden.

**Pitfalls:**
- Fitting before the web font loads measures the fallback and the line overflows or falls short after the swap; always refit after `document.fonts`.
- Vertical budget: a short line in a condensed face becomes enormous (9 Anton letters at 1440px are ~400px tall). Count letters per line against the viewport height before choosing the copy.
- `overflow:hidden` masks clip cap tops and accents at `line-height` below ~0.85; add top padding in em.
- Never use `getBoundingClientRect` for the measure while a transform is running: it returns the scaled width.
- Spans per letter break kerning; measure the same span structure you render, and keep a hidden plain-text `<h1>` for SEO and screen readers.

**Weight:** ~2 KB of JS, no libraries, one woff2 (Anton, ~19 KB). Transform-only animation, no rAF loop, near-zero GPU.
