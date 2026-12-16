# Homepage design: decisions

Decided 15 Dec 2026 in the Stage 2 menu. Sources: see `docs/references.md`. These choices sit on top of the hard rules in `docs/progress.md`.

## 1. The eight choices

| Topic | Choice | Borrowed principle from |
| --- | --- | --- |
| Mood | Bold and confident | Blaze |
| Colour | Dark base + one loud accent | Blaze |
| Fonts | One bold modern sans, several weights | Blaze |
| Opening | Crossfade photo band with headline, first row of work peeking below | Alive Films + Blaze |
| Work display | Mixed-size ("bento") grid, client + service on each tile | Blaze portfolio |
| Navigation | Frosted glass pill menu + separate solid "Start a project" button | Alive Films |
| Motion | Light: photo crossfade, tile hovers, inverting dot cursor (desktop only) | Alive Films + Blaze |
| Enquiry | Short form at the bottom of the homepage, WhatsApp button beside it | Earlier decision |

## 2. Design tokens (values reused everywhere)

**Colours**
- Background: `#121110` (warm near-black). Raised surfaces: `#1C1A18`.
- Text: `#F6F1E9` (warm off-white). Quiet text: `#B9B2A8`.
- Accent: `#FF2ED2` (Rishabh's hot pink). Rare: buttons, a few highlights. Text on the accent is dark (`#121110`), because white on pink is too hard to read.

**Type**
- Font: Funnel Display (free, Google Fonts licence), hosted on our own site, not fetched from Google. Weights 400, 500, 700.
- Headline: very large, weight 700, tight line spacing. About 88px on a laptop, 40px on a phone.
- Body: 16–18px, line height 1.6. Small labels: uppercase, letter-spaced.

**Shape and space**
- Corners: 24px on tiles and cards; menu and buttons fully rounded (pill).
- Space between sections: about 140px on a laptop, 64px on a phone.
- Content width: up to 1400px.

## 3. Page order (top to bottom)

1. **Menu:** logo left; frosted pill with Work, Services, Contact; solid pink "Start a project" button right. On phones: logo + button at the top; "Start a project" also pinned to the bottom of the screen at all times.
2. **Opening band:** 5 photos crossfading, headline and one short line over them, a dark gradient so the text stays readable. About 70% of the screen tall, so the first row of work shows below on a laptop.
3. **Work:** mixed-size grid of 8 tiles. Each tile: client name + service.
4. **Services:** four short panels (F&B photography; product photography; brand films and social video; design). Below: "We also do" line.
5. **Clients:** a strip of client names (logos later).
6. **Start a project:** 5-field form (name, brand, what you need as tap chips, budget band, email or phone) + WhatsApp button.
7. **Footer:** name, city, copyright.

## 4. Motion rules

- Crossfade: each photo holds 5 s, fades in 0.4 s. CSS only.
- Tile hover: photo zooms 4% and label brightens, 0.3 s.
- Cursor: 10px off-white dot that inverts colours beneath it; grows over links and tiles. Only on devices with a mouse. About 1 KB of JavaScript.
- Anyone whose device asks for reduced motion: no crossfade (first photo only), no zoom, normal cursor.

## 5. Clashes resolved

- **Crossfade vs 0.4 s rule:** fade kept at 0.4 s with a 5 s hold. No exception made.
- **Photos vs 1.5 MB limit:** first photo loads immediately; the other four load after the page shows. Each photo about 150 KB.
- **Form:** looks and behaves right now; actually sending enquiries arrives in step 5 (Cloudflare).

## 6. Photo brief for the placeholders

**Overall look:** warm and appetising. Beige, cream, amber, terracotta and deep brown, with dark backgrounds that sit well on our near-black site. Warm side light, soft shadows. Avoid cold blue light and busy, cluttered tables. One consistent colour grade across all shots so the page feels like one body of work.

**Opening band (5 photos, wide 16:9 for laptops, with a tall 4:5 crop for phones; keep the subject in the centre third)**
1. Burger, side-on at eye level, cheese melting, dark background, warm rim light.
2. Overhead North Indian spread (butter chicken, dal, naan) on dark stone, hands reaching in.
3. Cocktail being poured at a bar, amber light, the pour frozen mid-air.
4. Wood-fired pizza lifted from the oven on a peel, flames glowing behind.
5. A consumer product hero shot (drink can or snack pack) on a bold, warm colour backdrop, showing we work beyond restaurants.

**Work grid (8 tiles)**
1. Large square: chef plating a dish, close up, beige ceramics, neutral warm tones. *Restaurant campaign.*
2. Tall: latte art from above, cream and beige, morning window light. *Café launch.*
3. Wide: a biryani handi shown on a food delivery app tile, "work in context". *Cloud kitchen.*
4. Small: glossy chocolate dessert, dark and moody. *Dessert bar menu.*
5. Small: cold drink can with condensation on a bright backdrop. *Beverage brand.*
6. Tall: behind-the-scenes still, crew lighting a dish. *Brand film.*
7. Wide: snack packets on a pastel beige set. *Packaging design.*
8. Small: phone showing a bakery's Instagram grid. *Social content.*

Each placeholder shows its brief as a label until the real photo arrives.
