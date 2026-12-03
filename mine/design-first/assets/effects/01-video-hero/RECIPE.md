# 01 · Fullscreen video hero

**What it is:** a muted film loops behind the whole first screen; the headline sits on layered dark gradients, and thin "camera" UI frames it: corner marks, a chapter timeline that fills in sync with the film, a frame-accurate timecode, a pause button and an "in frame" caption that changes with each scene.

**Use for:** travel, hotels and cabins, outdoor gear, film and festival sites, real estate, any brand sold on atmosphere. **Avoid for:** tools and dashboards, pages read on slow mobile data first, brands without real footage (stock video reads as stock).

**Fits directions:** dark cinematic, editorial, type-led (big condensed headline over footage).

**Build:**
1. `<video class="film" autoplay muted loop playsinline preload="auto" poster="…jpg">` + `<source type="video/mp4">`, `position:absolute; inset:0; object-fit:cover`. Hero `height:100svh` (with `100vh` fallback), `min-height:620px`, `overflow:hidden`.
2. Right after the `<video>` tag, an inline script: if `prefers-reduced-motion: reduce`, `removeAttribute('autoplay')` and `pause()` — it runs during parsing, before the first frame can play.
3. Three gradient layers between film and text: top band `rgba(5,8,13,.62)→0` over 30 %; floor `0deg, .92 → .66 at 22 % → .22 at 48 % → 0 at 64 %`; left wall `90deg, .58 → 0 at 58 %`. Optional SVG-noise grain at 10 % `overlay` hides compression banding.
4. Footage: 12–20 s, H.264, 720p, ~1–3 MB, no audio track. Crossfades baked into the file; the loop seam is a hard cut, so start and end on calm frames.
5. `SCENES = [{t, caption, meta, fx}]` — start time of each shot. One rAF loop runs only while playing: reads `currentTime`, writes the timecode (`mm:ss:ff` at the file's FPS), each chapter fill `scaleX((t−start)/(end−start))`, and swaps the caption when the scene index changes (fade + 8px rise + 6px blur, 450 ms out, text swap, 450 ms in).
6. Chapter buttons seek to `start + 0.6 s` (past the crossfade). Pause button toggles `userPaused`; one `sync()` plays only if `!userPaused && !document.hidden && heroInView` (IntersectionObserver, threshold .05). If `play()` rejects (power saver), show the Play state.
7. Never fake a "sound on" control when the file has no audio.

**Phone:** per-scene focal point: `object-position: var(--fx) 50%`, `--fx` set from `SCENES[i].fx` (here 80 % boat, 19 % cabin, 60 % aurora) with a 1.6 s transition during the crossfade, no transition across the loop seam. Caption moves under the nav, copy stacks at the bottom, buttons full width 50px, chapter names hidden (numbers stay), floor gradient stronger (.95 → 0 at 66 %).

**Reduced motion:** no autoplay; the poster stays, the transport shows "Play"; caption and chapters still work as stills, no transitions.

**Pitfalls:**
- Autoplay needs `muted` + `playsinline` (iOS); without them the poster just sits there.
- A server without HTTP Range support (Python `http.server`) makes Chrome mark the file unseekable: chapter clicks snap to 0. Seek only inside `video.seekable`; fallback here fetches the file once into a blob URL.
- `object-position` must be chosen per shot for portrait screens — one centre crop loses the subject in at least one scene.
- Text over moving footage has no measurable contrast: test the brightest frame (here the sunset and aurora), not the poster.
- Keep the rAF loop off when paused or off-screen; `timeupdate` alone (4 Hz) makes the progress line stutter.

**Weight:** ~3 KB of JS, no libraries; the film is 1.1 MB (16 s, 720p, 575 kb/s) + a 68 KB poster. GPU cost is one video decode.
