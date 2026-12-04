# 25 · Glowing orb hero

**What it is:** a soft, glowing liquid sphere floats beside the headline. It breathes slowly, its colours swirl inside like warm smoke behind glass, and as the cursor comes close two small drops stretch out of it toward the cursor, as if it leans in to listen. While the "assistant" talks, the swirl speeds up and the glow brightens.

**Use for:** AI assistants, voice and audio products, tech startups, launches, wellness and meditation apps. **Avoid for:** content-heavy pages, shops, anything that must load instantly on very old phones, brands that are not about "something alive".

**Fits directions:** dark cinematic, tech/AI, premium minimal, calm/wellness.

**Build:**
1. One `<canvas>` behind the hero, raw WebGL1, one full-screen triangle (`[-1,-1, 3,-1, -1,3]`) and one fragment shader. DPR capped at 1.5.
2. Orb position and radius live in CSS (`--ox`, `--oy`, `--or: min(16.5vw, 26svh, 300px)`) on a `.still` element; JS reads its rect, so CSS media queries move the orb for every screen and the still fallback sits in exactly the same place.
3. Shape = metaball field `f = Σ rᵢ² / |p − cᵢ|²`: the main ball (R), and two small ones (0.42R, 0.3R). Inside is `f > 1` with a soft edge `smoothstep(.94, 1.06, f)`.
4. Small balls rest inside the big one on slow orbits. With a pointer: `pull = smoothstep` of `1 − (d − R)/(3.2R)` (1 at the rim, 0 three radii away); ball 1 sits at `centre + u·R·(0.3 + 1.15·pull)`, ball 2 at a 23° offset with 0.8 reach; the main ball shifts `0.06R·pull`. Ease them separately (`k = 1 − exp(−4.5·dt)` and `−2.6·dt`) so the drops lag like liquid.
5. Colour: domain-warped fbm (5 octaves) on `q = (p − c)/R`: `w = fbm(q·1.3 ± t)`, `n = fbm(q·1.7 + w·1.7)`; coral → amber by `n`, ice blue by `w.y`; thin filaments `pow(1 − |sin(11n + 2t)|, 14) × 0.14`.
6. Volume: fake normal `z = √(1 − |q|²)`; multiply colour by `0.62 + 0.48z`, darken toward the rim with `smoothstep(1, 3.2, f)`, add an ice fresnel `(1 − z)³ × 0.42`, a highlight blob upper-left, a thin light rim `exp(−|f − 1|·9) × 0.32`, and an outer glow `clamp(f)^2.2 × 0.42` on a near-black gradient. Add ±1.2% grain to kill banding.
7. Breath: R × (1 + 0.028·sin(2πt/3.6)). "Speaking" (0 → 1, eased 3/s): time runs 3× faster, glow +0.3, R +2%. A caption under the orb reveals a transcript word by word (160 ms per word) every 6 s; clicking the orb triggers it too.
8. `?preview`: the pointer is simulated on a slow loop that sweeps from three radii away in to the rim and back, so the drops reach out and retract on their own.

**Phone:** orb moves above the headline (`--or: min(19svh, 33vw)`), the copy is padded down by its diameter, the caption and second nav button hide; tap = pointer.

**Reduced motion:** one frame is rendered (fixed time, no breath, no loop); the caption shows a full line, no word reveal.

**Fallback:** no WebGL, a shader error, a lost context, or `?flat`: the `.still` CSS orb (three radial gradients + glow shadows) stays visible.

**Pitfalls:**
- The classic `fract(sin(dot(p, …)) × 43758)` hash breaks into square blocks on mobile and software GPUs; use a sin-free hash (`fract(p.xyx × .1031)` variant).
- Full-screen fbm is fill-rate heavy: cap DPR at 1.5, stop the loop off-screen (`IntersectionObserver`) and in hidden tabs.
- `gl_FragCoord` has y up: flip pointer y (`H − y`) or the drops reach the wrong way.
- Keep text off the glow's brightest part; a dark gradient floor behind the copy keeps contrast.
- Without the CSS fallback a blocked GPU leaves a black hole next to the headline.

**Weight:** ~6 KB of JS + shader inline, no assets; one draw call per frame, GPU-bound (fine on 2019+ phones at DPR 1.5).
