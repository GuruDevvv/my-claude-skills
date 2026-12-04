# 28 · Multilingual greeting intro

**What it is:** before the site appears, a full-screen coloured curtain flicks through "hello" in the languages of the brand's own cities (each with a small "language · city" caption and a progress line), ends on the brand's own line ("Come in."), then lifts away with a bowed bottom edge. The headline rises out of its masks and the photo cards land behind it. Once per session; a small "Say hi again" control replays it.

**Use for:** hostels and hotels with several cities, travel, international studios and portfolios, language schools, community and events brands. **Avoid for:** shops and tools people visit many times a day, landing pages for paid ads (every second before the offer costs), anything where the first screen must be crawlable instantly — and never longer than ~2.5 s.

**Fits directions:** editorial, playful, warm minimal, dark cinematic (dark curtain, light site or the reverse).

**Build:**
1. The site is plain HTML and fully visible without JS. The curtain is `position:fixed`, `display:none` unless `<html class="js">`, `aria-hidden`.
2. Words: 8–10 greetings tied to the brand (here the six cities + two more), last one the brand's line. Each gets its `lang` attribute; the serif stack ends with system faces that cover other scripts (`'Sylfaen','Noto Serif Georgian','Noto Serif'`), since the web font is Latin only.
3. Timing: first word holds 380 ms, the rest 115 ms each, last 520 ms, then lift 820 ms `cubic-bezier(.76,0,.24,1)`. Total ≈ 2.7 s. Wait for the greeting font at most 700 ms before starting.
4. Bowed edge: a `::after` ellipse (`border-radius: 0 0 50% 50% / 0 0 100% 100%`, height 22vh, same colour) hangs under the sheet; during the lift it scales Y 0 → 1 → 0.15. The sheet travels `-100% - 23vh` so the bow leaves the screen too.
5. Site entrance starts at 35 % of the lift: headline lines `translateY(105%) → 0` inside `overflow:hidden` lines (0.9 s, `cubic-bezier(.16,1,.3,1)`, 80 ms stagger), copy and buttons fade-rise at 300–540 ms, cards fly in from `translate 0 120px; rotate 8deg` (1 s, 100 ms stagger), the sticker pops last with an overshoot.
6. `sessionStorage` flag after the first run (wrapped in try/catch — it throws in some private modes). Replay button re-runs it. A CSS failsafe hides the curtain and shows the site after 4 s if the script dies.
7. `?preview`: ignore the flag and replay every 7.2 s.

**Phone:** greetings at `min(15vw, 9vh)`, the progress line hidden; headline 3 lines; buttons share a row; the three cards shrink into a 270 px cluster under the buttons with only the city tags; the city strip scrolls sideways.

**Reduced motion:** no curtain at all, the site is shown in its final state; the replay control is hidden.

**Pitfalls:**
- Running the intro on every visit: the third time it is an obstacle. Once per session, and skippable.
- Hiding the site from CSS for the intro: with no JS or a thrown error the visitor sees a blank coloured screen. Hide only under `.js`, and keep a timed failsafe.
- Non-Latin greetings in a Latin-only web font fall back to a random system face; name the fallback faces, and check the widest word fits on a phone.
- Labels of different length under the word make the progress line jump; give the caption a fixed `min-width`.
- `<img width height>` attributes set a real height: pair them with `height:auto` when you force `aspect-ratio`.

**Weight:** ~2 KB of JS, CSS transitions only; the cost is the photos (3 × ~60–130 KB WebP).
