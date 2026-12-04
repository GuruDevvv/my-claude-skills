# 03 · Split screen hero

**What it is:** the first screen is cut in two: two products (or two audiences) side by side, each with its own photo, headline and buy button. The half you point at (or tap) slides open to 70 %, the other folds to 30 % and its copy gives way to one tall vertical word. A round "try both" badge turns slowly on the seam and travels with it.

**Use for:** paired products (two scents, two roasts, two editions), two audiences (buyers / sellers, hosts / guests), light and dark lines, before/after, A/B pricing. **Avoid for:** a single product, three or more options (use tabs or cards), long copy, brands whose two photos cannot share one composition.

**Fits directions:** editorial, dark cinematic + light minimal side by side, product/luxury, type-led (the folded word).

**Build:**
1. Two photos with the SAME composition (same object position, same horizon, same light direction); only material and palette change. That is what makes the slide read as one piece. Here: bottle centred, base at ~72 % of the frame, 1536×1024 → 1600w webp ~55 KB each.
2. `.split{display:flex}`; each `.half` gets `flex-basis` from one variable: salt `var(--a)`, smoke `calc(100% - var(--a))`, `transition:flex-basis .8s cubic-bezier(.7,0,.2,1)`. The badge uses `left:var(--a)` with the same transition, so it stays on the seam.
3. State without JS: `.split:has(.salt:hover), .split:has(.salt:focus-within){--a:70%}` and the mirror rule. JS only adds `.is-salt / .is-smoke` for taps and preview; hover overrides the class when they disagree.
4. Photo sits in the top 64 % of the half (`height:var(--ph)`), masked to transparent over its last 28 % onto a solid colour that matches the photo's floor. The copy sits on that solid colour, so contrast is real, not guessed. Photo `scale(1.1)` at rest → `1.015` when its half is open (1.1 s, same easing).
5. Copy block has a FIXED width (`min(500px, 50vw − 72px)`) anchored bottom-left, so the text never re-wraps while the half grows. Shut half: copy `opacity 0, translateY(18px)` in .2 s; the vertical word (`writing-mode:vertical-rl; rotate(180deg)`, serif caps, letter-spacing .12em) fades in after .35 s, when the half is already narrow. A 45 % colour veil dims the shut photo (an overlay, not a CSS filter: filter + mask + transform drops the layer in some Chromium builds).
6. Centered logo uses `mix-blend-mode:difference` in white, so it flips dark/light exactly at the live seam. The nav must not have its own z-index (a stacking context would stop the blend).
7. Badge: SVG `textPath` on a circle, `textLength` = circumference so the letters spread evenly, `animation: spin 22s linear infinite`, paused when the tab is hidden or the hero is off-screen. The badge is a real link (the bundle offer).

**Phone:** halves stack (column), nav becomes a solid 64px bar, tap opens one half to 68 % of the height, the folded word turns horizontal ("SMOKE  No. 02") at the bottom, the paragraph is hidden, photo anchored left so the bottle stands right of the copy; badge (116px) rides the seam at the right edge.

**Reduced motion:** no transitions and no badge spin; hover/tap still switch the halves, instantly.

**Pitfalls:**
- Two unrelated photos make the slide look like two adverts glued together; draw or shoot them as a pair.
- Animating `flex-basis` triggers layout every frame: fine for two boxes, never put heavy content (video, canvases) inside the halves.
- Text that re-wraps during the slide looks broken: fixed-width copy, and hide the shut side's copy before it gets narrow.
- On touch, the first tap must open the half and not fire the button (`preventDefault` on the link until the half is open).
- The rotating text at small sizes falls under 12px: keep the SVG at ≥116px on phones or shorten the text.

**Weight:** ~1.5 KB of JS, CSS-only interaction; two webp photos ~105 KB total. GPU: two scaled images.
