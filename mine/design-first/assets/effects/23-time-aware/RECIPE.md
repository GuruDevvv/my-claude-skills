# 23 · Time-aware hero

**What it is:** the first screen follows the venue's clock. The sky gradient, the sun or the moon on its arc, the stars, the city's windows lighting one by one and the terrace string lights all come from the current hour; the greeting, the "what's on now" line, the second button, an open/closed clock pill and a day timeline with a "now" marker change with it. Visitors at 9 am and at 11 pm see two different, equally finished sites.

**Use for:** cafés, bars, restaurants, hotels, spas, bakeries, shops and services with opening hours or a day rhythm, radio and live shows. **Avoid for:** brands with no time story, pages that must look identical for screenshots and ads, sites where the photo of the place is the main sale (a drawn scene replaces it).

**Fits directions:** playful/illustrated, warm crafted, calm editorial, technical (mono type and a real clock).

**Build:**
1. Time source: the VENUE's time, not the visitor's: `Intl.DateTimeFormat('en-GB', {timeZone:'Europe/Rome', hour, minute})` (fallback: local time). Re-render every 30 s and on `visibilitychange`. `?time=HH:MM` pins a time for testing.
2. Sky: keyframes `[hour, top, mid, bottom, far city, near city, unlit window]` at 0, 4.6, 6.1 (dawn), 7.6, 12, 16.6, 18.6 (golden), 19.7 (sunset), 21.1, 24; linear RGB interpolation between the two neighbours, written to CSS variables on the hero: `linear-gradient(180deg, top 0, mid 58 %, bottom 86 %)`.
3. Text colour: compute WCAG contrast of light (#fbf6ee) and dark (#14182b) text against the sky top and the colour 45 % towards mid (where the copy sits); take the one with the better worst case. Buttons invert from the same variables. (A plain luminance threshold fails on the midday blue.)
4. Sun 06:00–19:30, moon 19:30–06:00 on `x = x0 + (x1−x0)·f`, `y = horizon − sin(πf)·lift`; desktop x .44–.96 of the width (clear of the left-aligned copy), lift 56 % of the height; phone x .1–.9, lift 20 % (stays under the copy). Opacity fades near the ends.
5. City: one generated SVG (`viewBox 1600×420`, `preserveAspectRatio="xMidYMax slice"`), far and near silhouettes as two paths, ~160 window rects, each with its own `data-on` / `data-off` hour (on 17.6–21.8, off 22.5–02.5; ~12 % early risers 05:36–08:36). Toggle a class only when a window's state changes; `transition: fill .5s`.
6. Night factor `--night` (smoothstep 05:12–06:36 down, 19:24–21:00 up) drives stars' opacity and the bulbs' glow (`calc(.25 + var(--night) × .75)`).
7. Greeting bands: 05:00 morning, 11:30 afternoon, 17:30 evening, 21:30 night; swap with fade + 10px drop, 360 ms. Timeline segments at `start/24 × 100 %`, labels absolutely positioned at the same %, the current service segment in amber.

**Phone:** shorter eyebrow, copy at the top, city 30svh, posts 12svh with a 70px light string, timeline labels hidden (the head line says the current service and until when).

**Reduced motion:** the current moment is drawn once and updates every 30 s without transitions; the preview's fast day does not run.

**Pitfalls:**
- Use the venue's time zone: a visitor in New York must not see "Good night" for a café in Europe at lunch.
- Contrast flips during dusk and dawn: test every hour (`?time=05:30`, `06:30`, `11:30`, `17:30`, `18:30`, `20:00`), not just noon and midnight.
- Hour arithmetic past midnight: shift hours before 05:00 by +24 so "bar until 01:30" and late windows stay continuous.
- Do not animate continuously for real visitors: one render a minute is enough; the per-frame loop is only for the gallery preview (24 h in 16 s).
- The static HTML must already be a complete moment (here early evening), or no-JS visitors see an empty sky.

**Weight:** ~4 KB of JS + ~14 KB inline SVG city; no images. GPU: one gradient and a few hundred SVG nodes, repainted once a minute.
