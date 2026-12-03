# Hero effects — first-screen motion

A library of live first-screen effects ships with the skill: `assets/effects/NN-slug/index.html` (a demo
on an invented brand, runs offline) + `RECIPE.md` (how to build it). The index below is the one source
of truth for choosing; each RECIPE holds the technique.

Designed with the owner 03.12.2026 and reviewed by Codex (its 19 findings shaped §3–§6). The one idea
that matters: **the user must judge motion on their own screen, not on someone else's demo.**

## 1. The question (Step 1)

Asked together with the screens question, only for a surface with a first screen (landing, promo,
portfolio, product page; not dashboards, forms, app screens, decks):
«Первый экран будет с движением или статичный?»
- «С движением» — к каждому варианту подберу свой эффект; выбранный соберу живым и покажу до остальной страницы.
- «Статичный» — обычные макеты; эффект можно добавить потом из библиотеки.

No answer, autonomous, «на твоё усмотрение» → static. BRIEF.md: `Движение: да | нет`.

## 2. Static branch

The usual path. The gallery header still offers the whole library. If the user later asks for an effect
(«давай как 17») → §5.

## 3. Motion branch

1. **Assign before drawing** (Step 4): for each of the six directions pick an effect with §4. A direction
   with no good fit stays static — fit beats variety, never stretch an effect to fill a quota.
2. **Draw the settled frame.** The image prompt describes the effect's *final, resting* state in that
   direction's style (headline edge to edge and fully set; the product at rest at its best angle; the
   photos landed). Never a mid-motion frame: the built page is compared with the mockup, the phone mockup
   and screens 2–3 are drawn from it, and visitors with reduced motion see exactly this frame.
3. **Gallery:** the variant gets `fx:"NN"` (a chip «▶ effect name» under its picture and a «Пример
   движения» button in «По одному» — they open the library demo) and `move` = one line «what moves and
   why» in its passport. Mark the assigned effects `pick:true` in `EFFECTS`. Say in the chat that the demo
   is the technique on another brand; their own version is built next.
4. **Pick 1–2.** The user names the closest direction (or two they hesitate between).
5. **Live first screen** (start of Step 7): build only the first screen of each named direction over its
   mockup, with the effect adapted (§4.6), real copy, desktop and phone. Run `check.mjs` (fit check
   included), serve, give the link: «вот ваш первый экран с движением». This is where motion is decided:
   keep it / try another effect (§5) / go static. Then build the rest of the page.

## 4. Choosing an effect for a direction

Read the index row of each candidate.
1. **Filter.** Drop it when the direction's composition has no carrier for it (`needs`), when its
   `avoid` matches the topic or audience, when the audience is phone-first on weak devices and it is
   heavy, when the copy is Cyrillic and the effect depends on a display font without Cyrillic (use a
   Cyrillic display font from typography.md or drop it), when it needs material the project lacks
   (footage, real data, real places — never invent routes, numbers or clients).
2. **Topic fit.** Strongest when the effect animates a prop from the project's own world (vibe card:
   topic props). Coffee: cup, light, beans, steam. A generic flourish scores zero.
3. **Mood fit.** The direction's mood row sets `energy` and `character`.
4. **What is noticed.** Write for each candidate: what the visitor notices in the first 2 seconds, which
   specific thing about *this* offer it shows (not «кофе горячий» — any coffee shop), and whether the
   meaning survives at rest. Can't answer honestly → next candidate.
5. **Variety, at equal fit:** prefer different families and energy levels across the six.
6. **Adapt, don't paste.** Keep the technique, change the object and copy to the project's world
   (3D flask → the client's product; giant headline → the client's line). Drop the demo's invented
   counters, routes and names. If the adaptation needs facts (map → real origin farms), use only facts
   the user gave.

## 5. Changing or adding an effect later

Say in one line what changes on the first screen. If the composition already carries it, build it
straight into the live first screen. If not, redraw the first screen for it (the chosen mockup as style
reference, the settled frame of the new effect), show it, then redo the dependent pictures it touched
(phone mockup, plates; screens 2–3 only if the look changed). Mix «№3 with the motion of №5»: keep №3's
composition, copy and style, take №5's behaviour if №3 has a carrier for it; otherwise one redrawn
version of №3 shown next to the original — saved as a new variant.

## 6. Building rules (every effect)

- **Meaning first, motion second.** Headline, copy and main button are in the HTML and readable with
  scripts off, a failed font, a slow network. Intro hiding only under `html.js`, font waits with
  `.catch()`, a CSS failsafe that shows everything after ~3 s.
- **Fits every screen shape** (check.mjs FAILs a headline below the fold at the short viewport).
- **Phone:** reserve the headline and the button first, the effect gets the rest; a compact still frame
  is fine. Cursor/drag effects need a touch or still alternative; important interactions get keyboard
  controls.
- **Reduced motion:** the settled frame, no loops or timers. Long loops get a pause control.
- **Performance:** one running preview at a time in the gallery; pause off-screen and in hidden tabs;
  fall back to the still frame on a slow device.
- **Offline:** fonts and media local, relative paths.
- **Check in time, not only at the end:** look at the load moment, the busiest frame and the end; text
  over moving pictures must stay readable through the whole motion.

## 7. Index

`needs`: big photo · footage · product object · big type · many images · interface · map/world.
`energy`: quiet · medium · loud. `family`: text · image · object · cursor · scroll · intro · data.
`weight`: light (CSS) · medium (canvas / video ≤2 MB) · heavy (WebGL).

| № | Effect | needs | energy | character | family | weight | fits | avoid |
|---|---|---|---|---|---|---|---|---|
| 01 | Video hero with chapters | footage or a strong photo (slow push-in from the plate) | quiet–medium | cinematic | image | medium | travel, hospitality, places, atmosphere brands | tools, dense SaaS, no visual material |
| 02 | Giant headline, edge to edge | big type, short line | loud | editorial | text | light | studios, architecture, portfolios, launches | long or wordy lines; display font without the needed script |
| 04 | 3D product turning with the cursor | one physical product | medium | crafted | object | heavy | physical products, DTC, gear | services, no product, weak phone-first audience |
| 06 | Photo collage landing on a table | many photos | medium | crafted / playful | image | light | photo, events, travel, craft, food | corporate, finance, no own photos |
| 10 | Typewriter + live terminal | interface | medium | technical | text | light | AI tools, developer products, SaaS | emotional / lifestyle brands |
| 17 | Globe with live arcs | map/world, real geography | medium | technical | data | medium | payments, logistics, global networks | local businesses, no geographic story, invented data |

25 more effects are being added; until then the motion branch picks from these six and leaves a
direction static when none fits.
