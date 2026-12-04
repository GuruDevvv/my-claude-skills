# 26 · WebGL displacement slideshow

**What it is:** three full-screen photos that flow into each other like liquid. A soft noise edge sweeps across the frame, both pictures bend along the noise (strongest mid-way) with a faint RGB split and a thin bright seam; each photo creeps from scale 1 to 1.06 while it is on screen. The product name slides out and the next one rises under a line mask; three bars show the time and switch slides on click.

**Use for:** perfume and cosmetics, fashion, hotels and wine, jewellery, premium product lines with 3–5 strong photos of one mood. **Avoid for:** news and shops with many products, phone-first audiences on old devices, photos with very different brightness (the seam shows a muddy middle).

**Fits directions:** editorial, luxury, light/airy (cream veil + ink text here), dark cinematic (swap the veil for a dark one).

**Build:**
1. Markup first: the three photos as real `<img class="still">` stacked in the hero (first one `.on`), a `<canvas>` above them. No JS = first photo + full copy. JS adds `.gl` to the hero only after the shader compiled and all textures uploaded; then the canvas shows and the stills hide.
2. Load every image (`decode()`) before the first transition; upload each once as a texture (`CLAMP_TO_EDGE`, `LINEAR`, no mipmaps, `UNPACK_FLIP_Y`). Canvas DPR `min(devicePixelRatio, 1.5)`.
3. One full-screen quad. Cover in the shader: `s = rs<ri ? (rs/ri, 1) : (1, ri/rs); uv = (v − .5)·s/zoom + .5` with screen ratio `rs` and image ratio `ri`.
4. Mask: `f = fbm(v·aspect·2.4 + t·.04)·.62 + (1 − v.x)·.24 + v.y·.14` (5 octaves value noise, hash without `sin` so it stays smooth on mediump GPUs); threshold `th = mix(−.25, 1.25, p)`; `m = 1 − smoothstep(th − .14, th + .14, f)` (0 = current, 1 = next).
5. Bend: `d = sin(πp)`, `dir = (fbm − .5, fbm₂ − .5)·2`; current samples at `v + dir·d·.10·(.4 + m)`, next at `v − dir·d·.10·(1.4 − m)`. RGB split: R and B taps offset by `±dir·d·.010`. Seam: `+ smoothstep(.14, 0, |f − th|)·d·.10`.
6. Timeline in one rAF loop: hold 4.2 s, transition 1.1 s with power2.inOut `(x<.5 ? 2x² : 1 − (−2x+2)²/2)`. Zoom per slide `1 + .06·min(1, shownMs / (hold + 2·trans))`. The active bar fills `scaleX(t/hold)`.
7. Text: each line in an `overflow:hidden` mask; out = `translateY(−108%)` 450 ms ease-in, swap the text, jump to `+108%` without transition, then back to 0 in 700 ms `cubic-bezier(.7,0,.3,1)`. Kicker dash takes the slide's accent colour.
8. Fallbacks: no WebGL, a failed compile or `webglcontextlost` → stills crossfade (`opacity .9s`) on the same timeline. Loop pauses when the hero is off-screen or the tab hidden.

**Phone:** veil moves from the left side to the bottom (`.96 → 0 at 76 %`), name `clamp(54px,16vw,72px)`, one full-width button, bars without names, the kicker drops its second half.

**Reduced motion:** no shader, no autoplay, no zoom: the first still stays; bars still switch photos instantly.

**Pitfalls:**
- `fract(sin(dot(p, …))·43758)` hashes turn blocky on mediump GPUs: use an arithmetic hash and request `highp` when available.
- Upload textures before the first transition or the first sweep reveals black.
- Bright photos under light text fail contrast; here the text is ink on a cream veil, which also hides the seam's busiest area.
- Clicks during a transition: finish the old one instantly (`cur = next`) before starting the new one.
- Keep the canvas DPR capped; at 3× a phone runs 9× the fragment work for no visible gain.

**Weight:** ~5 KB of JS incl. shaders, no libraries; three webp photos (67 + 131 + 122 KB). GPU: one full-screen fragment shader with 6 texture taps and 2 fbm calls per pixel during transitions (idle frames draw the same shader at p = 0).
