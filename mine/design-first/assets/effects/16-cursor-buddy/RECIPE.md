# 16 · Cursor-following character

**What it is:** a big hand-drawn mascot next to the headline watches the visitor: pupils, face and whole body follow the cursor at three different strengths, it blinks on its own, perks up (brows up, mouth open, ears out) when the cursor comes near the main button, giggles and squashes when poked, and goes back to reading its book when the cursor leaves.

**Use for:** kids' apps and edtech, pet brands, casual games, friendly consumer tools, onboarding and waitlist pages. **Avoid for:** finance, health, legal, luxury, B2B, anything that must feel serious; brands without a character (a generic blob reads as clip art).

**Fits directions:** playful, warm/illustrated, bright flat colour, soft rounded type.

**Build:**
1. One inline SVG, `viewBox 0 0 420 470`, layered groups: `.squash` (click bounce) → `.rig` (body tilt, `transform-origin` at the feet, `transform-box:view-box`) → ears, body, `#face` (eyes, brows, cheeks, mouth) → `.pupil` groups. The prop (book) sits outside `.rig` so it stays planted.
2. Each eye is a `clipPath` ellipse; inside it the white, the pupil group and an eyelid `<rect>` in the body colour. The clip keeps pupils inside the eye at any offset.
3. On `pointermove` store the client position. Per frame: vector from the SVG centre (`getBoundingClientRect`) to the pointer, unit `u`, distance `d`. Pupils `u × 13 × min(1, d/(180·scale+60))` SVG units; face `u × 12 × min(1, d/500)` (y × 0.7); tilt `clamp(dx / (vw/2)) × 6°`; ears counter-rotate `−0.9 × tilt`.
4. Smooth everything with `k = 1 − exp(−9·dt)` (frame-rate independent). Write transforms as SVG `transform` attributes for groups, CSS `rotate()` for the rig.
5. Blink: lids `scaleY 0 → 1 → 0` over 150 ms (`transform-origin` top, `transform-box:fill-box`), random gap 2.6–5.2 s; a poke also triggers a blink.
6. Moods drive a speech bubble (`aria-live="polite"`): hello / near the CTA (distance < 170 px from its centre) / poked / reading (no pointer for 6 s or it left the window → pupils drop to the book, a page lifts). Swap text with a 180 ms scale-out, spring back in.
7. Poke = click or Enter/Space on the focusable SVG: restart a `.boing` keyframe (scale 1.1/0.86 → 0.94/1.08 → 1.03/0.97 → 1, 620 ms).
8. Never had a pointer (phones, first second): a slow look-around (`sin(t·0.7)`, `sin(t·0.43)`), so the character is alive without hover.
9. `?preview`: a fake cursor runs a 12 s script: figure-eight → glides to the CTA and hovers (excited) → leaves the screen (reading); a poke every 12 s.

**Phone:** character moves above the headline, right-aligned, `min(54vw, 29svh)`, the bubble sits to its left (max-content, ≤160 px); the side tag is hidden; tap anywhere = the character looks there.

**Reduced motion:** no loop, no blink, no sway; one calm pose looking out, the bubble still says hello and poking only changes the line.

**Pitfalls:**
- `transform-box` matters: `view-box` for pivots given in SVG units, `fill-box` for the eyelids, or rotations swing around the page corner.
- Strokes inside a group with no `fill="none"` get filled black (open paths become blobs).
- Pupils without a clip escape the eye on long reaches; clamp the reach to `rx − pupil r − 3`.
- Don't run the rAF loop forever: stop it when the hero is off-screen or the tab hidden, restart on return.
- A mascot that stares while the visitor reads gets creepy; let it look away (the book) when idle.

**Weight:** ~5 KB of JS, ~6 KB of inline SVG, no images; one rAF loop updating ~6 attributes per frame. Light.
