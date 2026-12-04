# 09 · Tilted product UI

**What it is:** under a centred headline sits a large product screen, tipped back in 3D like a laptop lid opened past upright. As the visitor scrolls the first 400 px, the screen lowers flat in front of them and its shadow deepens: the interface "lands on the desk".

**Use for:** SaaS, apps, dashboards, internal tools, any product whose interface is the strongest proof. **Avoid for:** products with no real UI to show (a fake dashboard is worse than none), emotional/lifestyle brands, pages where the hero must work without scrolling (kiosk, single-screen promos).

**Fits directions:** tool/product, clean light SaaS, dark technical (dark UI on a dark glow), editorial-minimal (monochrome UI).

**Build:**
1. Build the screen as **real HTML**, not an image: sidebar, header, 4 stat cards, a main panel (calendar/chart/table) and a side panel. Size everything inside it in `em` and set the screen's `font-size: calc(min(1180px, 100vw - 64px) / 82)` — the whole UI then scales as one picture and stays sharp.
2. Wrapper `.stage`: `perspective:1500px; perspective-origin:50% 0`. Screen: `transform-origin:50% 0; transform: rotateX(calc(32deg * (1 - var(--p)))) scale(calc(.86 + .14 * var(--p)))`. 30–36° reads well; above 40° the UI becomes unreadable.
3. One custom property `--p` (0..1) drives tilt, scale, shadow (`y 30→80px, blur 60→120px, alpha .28→.48`) and the glow behind (fades to 55%, sinks 60px). CSS defaults to `--p:0`, so with no JS the screen still shows tilted and complete.
4. JS: `target = clamp(scrollY / 400)`, then lerp `cur += (target - cur) * .14` in rAF only while it moves, and write `--p = smoothstep(cur)`. Listen to `scroll` passive; the loop stops itself when settled.
5. Entrance: the stage (not the screen, so the transforms don't fight) rises `translateY(60px)→0` with opacity, 1.1 s `cubic-bezier(.16,.84,.3,1)`, `fill:'backwards'`.
6. Glow: an absolutely positioned blurred (60px) radial gradient of the brand colour plus a second hue, `z-index:-1` behind the screen.
7. Headline sizes `min(5.6vw, 8svh, 82px)`; the screen starts ~40–60px under the buttons, so at 1280×640 the top 150–200px of the tilted UI peeks above the fold as a hint to scroll.
8. Give the page real content after the hero (logos, features) — at least `100vh + 400px` tall, or the flatten can't complete.
9. `?preview`: the gallery iframe can't be scrolled by a person, so the script scrolls the page itself: hold tilted 1 s, scroll down over 2.1 s, hold flat, scroll back, 7 s loop.

**Phone:** below 768px tilt 15°, start scale .92, perspective 900px; the UI switches to its own phone layout (no sidebar or side panel, stats 2×2, two calendar columns, 12px minimum text) instead of a shrunken desktop screenshot.

**Reduced motion:** `--p:1` from CSS, the screen lies flat, no entrance, no scroll link.

**Pitfalls:**
- `text-align:center` from the hero leaks into the UI — reset it on the screen.
- A shrunken desktop UI on a phone has 4px text: give the screen a real responsive layout.
- Lines crossing UI blocks (a "now" marker) must sit under them (`z-index`), or they strike through names.
- Don't animate `box-shadow` on a huge element every frame on weak phones: if it stutters, fade a pre-blurred shadow layer's opacity instead.
- Coloured chips with white text (avatars, tags) fail contrast fast — darken them a step.

**Weight:** ~1.5 KB of JS, no images; GPU medium-light (one large 3D-transformed layer).
