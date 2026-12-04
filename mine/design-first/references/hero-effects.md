# Hero effects — first-screen motion library

A library of live first-screen effects ships with the skill: `assets/effects/NN-slug/index.html` (a demo
on an invented brand, runs offline) + `RECIPE.md` (how to build it). The index below is the one source
of truth for choosing; each RECIPE holds the technique.

## 1. Where it appears

The mockups stay static. Under each variant the gallery lists up to 4 effects that fit it (`fx` on the
variant), each opening full screen. The header carries a glowing «Эффекты первого экрана · N» button that
slides down a strip of 3–4 effects picked for this project (`pick:true` in `EFFECTS`) and a tile to the
whole library (mockups.md §2). The user looks at the demos when they like; an effect is built only when
they ask for one (§3).

## 2. Picking effects: up to 4 per variant, 3–4 for the strip

For each variant run the steps below over the index and keep up to 4 that pass, best first, as its `fx`
(fewer is fine; none is fine). For the strip take the 3–4 that fit the six directions best (or the chosen
one, if the gallery is refreshed after the pick).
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
5. **Variety, at equal fit:** prefer different families and energy levels among the picks.
6. **Adapt, don't paste.** Keep the technique, change the object and copy to the project's world
   (3D flask → the client's product; giant headline → the client's line). Drop the demo's invented
   counters, routes and names. If the adaptation needs facts (map → real origin farms), use only facts
   the user gave.

## 3. When the user asks for an effect

Say in one line what changes on the first screen. If the composition already carries it, build it
straight into the page. If not, redraw the first screen for it (the chosen mockup as style
reference, the settled frame of the new effect), show it, then redo the dependent pictures it touched
(phone mockup, plates; screens 2–3 only if the look changed). Mix «№3 with the motion of №5»: keep №3's
composition, copy and style, take №5's behaviour if №3 has a carrier for it; otherwise one redrawn
version of №3 shown next to the original — saved as a new variant.

## 4. Building rules (every effect)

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

## 5. Index

`needs`: big photo · footage · product object · big type · many images · interface · map/world · character · data · none.
`energy`: quiet · medium · loud. `family`: text · image · object · cursor · scroll · intro · data · layout.
`weight`: light (CSS) · medium (canvas / video ≤2 MB) · heavy (WebGL).

| № | Effect | needs | energy | character | family | weight | fits | avoid |
|---|---|---|---|---|---|---|---|---|
| 01 | Video hero with chapters | footage or a strong photo (slow push-in from the plate) | quiet–medium | cinematic | image | medium | travel, hospitality, places, atmosphere brands | tools, dense SaaS, no visual material |
| 02 | Giant headline, edge to edge | big type, short line | loud | editorial | text | light | studios, architecture, portfolios, launches | long or wordy lines; display font without the needed script |
| 03 | Split screen hero | product object | medium | editorial, crafted | layout | light | perfume/cosmetics pairs, coffee roasts, two audiences, light/dark product lines | single product, 3+ options, long copy, mismatched photos |
| 04 | 3D product turning with the cursor | one physical product | medium | crafted | object | heavy | physical products, DTC, gear | services, no product, weak phone-first audience |
| 05 | Curtain reveal intro | big photo | medium | cinematic, crafted | intro | light | supper clubs, theatres, hotels, restaurants, wedding venues | SaaS/tools, news, shops visited daily, fast-task pages |
| 06 | Photo collage landing on a table | many photos | medium | crafted / playful | image | light | photo, events, travel, craft, food | corporate, finance, no own photos |
| 07 | Video inside text | footage · big type | loud | cinematic | text | medium | outdoor/travel, sport & swim clubs, festivals, music releases, adventure brands | long headlines, tools/dashboards, brands without real footage, thin fonts |
| 08 | Bento grid hero | interface | medium | technical, editorial | layout | light | SaaS with several features, ops/back-office tools, restaurant & retail software, marketplaces, fintech dashboards | single-feature products, luxury/art brands, headline-led content pages, pure storytelling |
| 09 | Tilted product UI | interface | medium | technical | scroll | light | SaaS, dashboards, internal tools, B2B apps, analytics | products with no real UI, lifestyle/emotional brands, single-screen promos, kiosk pages |
| 10 | Typewriter + live terminal | interface | medium | technical | text | light | AI tools, developer products, SaaS | emotional / lifestyle brands |
| 11 | Rotating word | big type | medium | playful | text | light | multi-use products, DTC shops, studios/agencies, courses, consumer apps | luxury, legal/medical/finance, ad screenshots, >5 options |
| 12 | Chat-style hero | interface | medium | playful, editorial | layout | light | booking & rentals, concierge, delivery, clinics & consultations, AI assistants | products with no human/assistant, luxury needing silence, legal/finance audiences wary of bots |
| 13 | Interactive grid background | none | medium | technical | cursor | medium | dev tools, infrastructure/APIs, security, data platforms, dev conferences | warm consumer brands, food/wellness, kids, luxury, phone-first audiences |
| 14 | Letterbox cinematic intro | big photo | loud | cinematic | intro | light | films & series, festivals, cars, travel, premium launches | shops, tools, daily-use apps, photos without a strong horizon |
| 15 | Column split hero | big photo | medium | editorial | scroll | light | fashion & lookbooks, photographers, model agencies, magazines, music artists | food, real estate, data/tools, pages needing the photo read instantly |
| 16 | Cursor-following character | character | medium | playful | cursor | light | kids' apps, pet brands, casual games, friendly consumer tools, onboarding | finance, health, legal, luxury, B2B |
| 17 | Globe with live arcs | map/world, real geography | medium | technical | data | medium | payments, logistics, global networks | local businesses, no geographic story, invented data |
| 18 | Auto-scrolling work wall | many images | loud | playful, editorial | image | light | design studios, agencies, photographers, illustrators, asset marketplaces | under ~12 works, luxury/medical, single product, long-read first screens |
| 19 | Choose-your-path hero | big photo | medium | cinematic | layout | light | travel, two audiences (B2B/B2C), schools with two tracks, rent/buy, services | single offer, 3+ choices, SEO-critical landings, price-first pages |
| 20 | Single word hero | big type | quiet | editorial · crafted | text | light | bakeries & food, perfume/fashion drops, manifesto brands, calm/sleep products, launch teasers | SaaS, shops, products needing explanation, comparison pages |
| 21 | Sound-on hero | none | quiet | cinematic, editorial | intro | medium | music labels, radio and podcasts, sleep and focus apps, festivals, wellness | shops, SaaS, news, office tools |
| 22 | Shrink-to-header hero | big type | quiet | editorial, crafted | scroll | light | restaurants, cafés/bakeries, hotels, magazines, fashion/craft brands | long names, SaaS explainers, logo-only names, short pages |
| 23 | Time-aware hero | none | medium | playful, crafted | data | light | cafés/bars, restaurants, hotels, spas, shops with opening hours, live radio | brands with no time story, ad-identical pages, photo-led venues |
| 24 | Live data hero | data | loud | technical, editorial | data | light | fintech/payments, energy & utilities, logistics, marketplaces, climate/impact SaaS | products with no real-time story, calm luxury/wellness, small or unflattering numbers |
| 25 | Glowing orb hero | none | medium | technical, cinematic | object | heavy | AI assistants, voice products, tech startups, launches, wellness apps | content-heavy pages, shops, old-phone audiences, serious B2B |
| 26 | WebGL displacement slideshow | many images | medium | editorial, cinematic | image | heavy | perfume & cosmetics, fashion, hotels, wine, jewellery | news, big catalogues, weak phones, mixed-brightness photos |
| 27 | Isometric scene hero | map/world | medium | playful, crafted | object | medium | logistics and delivery, civic services, proptech, games, kids' products | luxury, editorial, finance, photo-led brands |
| 28 | Multilingual greeting intro | none | medium | playful · editorial | intro | light | hostels/hotels, travel, international studios & portfolios, language schools, community/events | daily-use tools, paid-ad landings, shops, pages needing instant content |
| 29 | Draggable stickers hero | big type | loud | playful, crafted | layout | light | creative studios, agencies, youth and snack brands, festivals, merch | finance, health, legal, B2B SaaS, minimal luxury |
| 30 | Hand-drawn annotations | big type · interface | medium | playful · crafted | text | light | education/tutoring, writing & feedback tools, notes/team apps, agencies explaining a method, friendly B2B | luxury, serious finance/legal/medical, dark pages, often-changing headlines |
| 31 | Expanding video on scroll | footage | medium | cinematic, editorial | scroll | medium | real estate & architecture, hotels & retreats, film launches, venues, products with footage | shops, content-heavy sites, slow mobile data, products that must show full-size at once |

