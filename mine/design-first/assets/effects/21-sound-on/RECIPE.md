# 21 · Sound-on hero

**What it is:** a quiet first screen with one big "Turn sound on" button. Pressed, a slow ambient piece fades in, composed live in the browser, and the page listens to itself: radial bars follow the spectrum, the central disc swells and throws a ring on every beat, the headline letters ripple, the glow brightens. Muted, the bars barely breathe.

**Use for:** music labels, radio and streaming, podcasts, sleep / focus / meditation apps, festivals and events, sound designers. **Avoid for:** shops, SaaS, news, anything visited at work in open-plan offices, pages where sound is not the product.

**Fits directions:** dark cinematic, editorial, calm/wellness, type-led (serif), retro hi-fi.

**Build:**
1. Nothing audio exists until the first click (`new AudioContext()` inside the handler): autoplay rules forbid sound without a gesture, and the page must never start sound by itself. Label the button with what will happen ("Turn sound on"), `aria-pressed` for state.
2. Graph: voices → `master` gain → `DynamicsCompressor` (−20 dB, 3:1) → `AnalyserNode` (fftSize 512, smoothing 0.82) → destination. Sends: a `ConvolverNode` with a generated 3.4 s impulse (noise × (1−t)^2.6) and a 0.42 s feedback delay (0.38, low-passed at 2.2 kHz).
3. Music = rules, not files: per channel a list of chords (MIDI), a BPM, a sparkle rate, optional rain. Chord every 8 beats: two triangle oscillators per note detuned ±6 cents (sine for the root), 2.6 s attack, 3.2 s release, into a low-pass at 1 kHz swept by a 0.06 Hz LFO (±450 Hz). Beat = sine "thump" 82 → 44 Hz in 0.28 s. Sparkles = sine notes two octaves up, 1.8 s decay, into the delay. Rain = looped white noise, band-pass 3.2 kHz.
4. Scheduler: every 60 ms schedule everything up to `currentTime + 0.25` s ahead (never schedule with `setTimeout` timing alone). Push each beat time into a queue; the render loop fires the ring/letter ripple when `currentTime` passes it, so visuals sit exactly on the sound.
5. On: `master.gain` linear ramp 0 → 0.8 in 0.6 s. Off: ramp to 0 in 0.4 s, then `ctx.suspend()`. Tab hidden: suspend and stop the scheduler; back: resume.
6. Bars: 96 around the disc, mirrored halves (48 analysed). Bin index `1 + (i/48)^1.35 × 64`, value `(bin/255 × (0.62 + 1.5·i/48))^1.6` to lift the quiet highs; attack fast (`k` 18/s), release slow (6/s).
7. Disc: scale `1 + kick × 0.035 + level × 0.03`, `kick` decays `exp(−5·dt)`. Rings live 2.6 s, radius R × (1.05 + 0.9·age). Glow alpha `0.1 + level × 0.55`.
8. Headline: split into letter spans inside word spans (`white-space:nowrap`), plain text kept for screen readers in a visually-hidden span; on a beat restart a 0.62 s `translateY(−0.09em)` keyframe, delay `i × 18 ms`.
9. `?preview`: no audio at all; an 11 s script flips the UI to "on", fakes a music-like spectrum and beats at 56 BPM, then goes quiet again.

**Phone:** the disc moves above the headline (`min(84vw, 34svh)`), the sound button goes full width, the second button and the long status texts hide; canvas lettering has a 9 px floor.

**Reduced motion:** the canvas is drawn once (still disc, short even bars), no letter ripple, no ring; sound still works on click because the visitor asked for it.

**Pitfalls:**
- iOS plays Web Audio through the ringer switch: a silenced phone hears nothing. Say "headphones recommended", never promise sound.
- Creating the `AudioContext` at load logs a console warning and starts suspended; create it in the click.
- Oscillators are single-use: start/stop each note and let them be garbage collected; never keep hundreds alive.
- Without a compressor, overlapping chords clip; keep peak voice gains ≤ 0.1.
- An analyser of a mostly-bass signal makes a lopsided ring; apply the tilt and a log-ish bin map.

**Weight:** ~9 KB of JS, no audio files, no images; one 2D canvas; CPU for ~20 live oscillators is negligible.
