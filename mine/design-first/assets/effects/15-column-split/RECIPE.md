# 15 · Column split hero

**What it is:** the key photo is cut into 7 vertical columns with 6px paper-coloured gaps. While the hero is pinned, each column slides up or down at its own speed: on arrival the picture is scattered, halfway through the scroll the columns lock into one clean frame, and they scatter again as the visitor leaves. A giant collection name, a look card and a thin progress meter sit on top.

**Use for:** fashion and lookbooks, photographers, model agencies, magazines and art-direction studios, music artists with one strong portrait. **Avoid for:** products that need the photo read instantly (food, real estate), pages without a high-contrast figure on a calm background, data and tools.

**Fits directions:** editorial, type-led, fashion/luxury, warm/analog (light paper theme here, works dark too).

**Build:**
1. Pinned hero: outer section `height:220svh`, inner `position:sticky; top:0; height:100svh`. Progress `p = clamp(−rect.top / (sectionHeight − innerHeight), 0, 1)`.
2. The real `<img>` (the "still") is in the HTML, so without JS the hero shows the whole photo. JS builds the columns, then hides the still.
3. Columns: `n` odd (7 desktop, 5 phone). `cw = (W − 6·(n−1)) / n`; column `i` at `left = i·(cw+6)`, `overflow:hidden`. Inside, an `<img>` with `left = −x`, `width = W` (the panel width), `top:−130px; height:calc(100% + 260px); object-fit:cover` — every column shows its own slice of one full-width picture, with 130px of overscan above and below so a shift never shows an empty edge.
4. Speeds array, e.g. `[−1, .55, −.35, .9, −.75, .3, −.55]` (phone `[−1, .6, −.4, .8, −.7]`). Shift `= speed × (p − .5) × 2 × AMP`, AMP 120px desktop / 80px phone (keep under the overscan). At `p = .5` every shift is 0: the frame is whole.
5. Smoothing like a scrub of ~0.6 s: `cur += (target − cur) × 0.12` per frame; rAF only runs until `|target − cur| < .0005`, and only while the panel is on screen and the tab visible.
6. The gaps are the column container's background (paper colour), while the panel itself is dark so text contrast stays measurable and safe if the photo fails.
7. Text layer above (`pointer-events:none` except links): giant name `clamp(96px, min(15.5vw, 25svh), 300px)` in a condensed display face, a lede, a look card (name, price, swatches, "Shop the look"), a 140px progress line with a mark at the middle where the frame locks.
8. `?preview`: no scrolling; progress runs `0.5 − 0.5·cos(2π·t/7 s)` (0 → 1 → 0) with no lag.

**Phone:** 5 columns, AMP 80px, the column image re-centred on the figure (`object-position:42% 30%`), the look card shrinks to one row (name + price | button), the secondary button and the meter hide, the bottom gradient grows to 62 %.

**Reduced motion:** the columns stay at progress 0.5 (one whole frame, gaps as a static graphic); scrolling moves nothing.

**Pitfalls:**
- An even column count puts a gap straight through the face; use an odd count and centre the figure on the middle column.
- Each column holds its own copy of the image: same URL, so one download, but 7 decoded layers — keep the file ≤ 200 KB and `will-change` only on the inner images.
- Shift must stay below the overscan or the panel background flashes at the column ends.
- Text over the columns must not rely on the photo for contrast: give the panel a dark fallback colour and a bottom gradient.
- Overscan makes the column image taller than the still, so `object-fit:cover` crops wider; set the column focal point separately from the still's.

**Weight:** ~2 KB of JS, no libraries; one 41 KB webp. GPU: 7 transformed layers while scrolling.
