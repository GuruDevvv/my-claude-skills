# 04 · Interactive 3D product

**What it is:** the product itself, rendered in real 3D next to the headline, slowly turns to face the cursor with a soft, damped lag and bobs gently on its own, a contact shadow breathing under it.

**Use for:** single-product launches and DTC shops: drinks, bottles, flasks, cosmetics, candles, speakers, any round object. **Avoid for:** services, multi-product catalogues, content-heavy pages, products that are not roughly a solid of revolution (unless you have a real model).

**Fits directions:** tool/product, editorial, premium minimal, playful (with bright colourways).

**Build:**
1. Raw WebGL1, no library. Mesh = lathe: a 2D profile `[r, y]` spun around Y in 96 segments. Split the profile into parts (body / collar / cap) so hard edges keep crisp normals; per-point normal = `(dy, -dr)` of neighbouring points, normalised. Use x = −r·cosθ so the texture reads left→right from the front; θ = (u − 0.25)·2π puts u = 0.5 at the front.
2. Label = a 2048×1024 2D canvas: u wraps around, v = height. Draw art centred at u = 0.5 with `ctx.scale(SX,1)`, where `SX = (H/1024) / (2πr/2048)` (≈1.54 here), so letters are not squashed. Wrapping patterns use integer sine frequencies so the seam at u = 0/1 is invisible. Wait for `document.fonts.load()` (cap 1.5 s), then redraw and re-upload.
3. Upload with mipmaps + `REPEAT` on S, anisotropic filtering if available. Per-vertex `aMetal` flag picks the material.
4. Shader: key light upper-left (warm, 1.25), cool fill right (0.45), warm rim behind-right × Fresnel⁴ (1.8). Powder coat: Lambert + Blinn spec (power 36, 0.22) + faint env sheen. Steel: fake studio env — `atan(R.x,R.z)` against two tall softbox stripes gives the vertical highlights of a product shot. Reinhard tone map, gamma 2.2.
5. Shadow: one quad on the floor (y below the base), radial alpha `(1−smoothstep(0,1,d))²`, drawn first with blending; scale and alpha drop as the object rises.
6. Motion: target from the pointer relative to the stage centre, normalised by half the viewport: yaw = x·1.05 rad, pitch = y·0.22 rad. Ease with `k = 1 − exp(−3.2·dt)` (frame-rate independent). Idle: bob sin(1.15t)·0.06, roll 0.03 ± 0.03, yaw wobble ±0.06.
7. No pointer for 5 s (and always in `?preview`): autopilot on a figure-eight, `x = sin(s)·0.85, y = sin(2s)·0.55`.
8. Camera fov 30°, z = 6.4; on tall stages widen the fov so the object keeps its size.
9. Colourway swatches redraw the label canvas and re-upload: a cheap, convincing "configurator".

**Phone:** stage goes above the copy (52vh, min 360px), side tags and the "move" hint are hidden, autopilot carries the motion since there is no hover. Canvas DPR capped at 2.

**Reduced motion:** one static frame at a three-quarter angle, no float, no loop; it redraws only on resize or colour change.

**Fallback:** no WebGL (or `?flat`): the label canvas itself is shown as a flat, rounded 2D image.

**Pitfalls:**
- Fonts drawn into a canvas before they load fall back silently: always redraw after `document.fonts.load`.
- Forgetting the horizontal stretch (SX) makes every letter look condensed on the cylinder.
- Mirror text: sign of x in the lathe decides it, check with a word, not a pattern.
- Keep the loop off when hidden: IntersectionObserver + `visibilitychange`, otherwise the GPU runs forever.
- 16-bit indices cap the mesh at 65 535 vertices; 96 segments × ~45 profile points is ~4.4k.

**Weight:** ~12 KB of JS inline, no assets; one 8 MB texture in GPU memory (2048×1024 RGBA + mipmaps); one draw call plus the shadow quad. Light on any GPU.
