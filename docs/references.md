# Reference sites: what we learned

Studied 15 Dec 2026. Each site was checked on its homepage and one inner page, at desktop (1256px) and phone (390px) widths. Fonts, colours and spacing were read from each page's live CSS.

**Rule:** we borrow principles only. No code, images, text, logos or exact layouts from these sites.

---

## 1. Blaze Co. (blazecorporation.in)

**What it does.** A full-service digital agency (branding, web, video, marketing). The homepage is a long, dark page that tells their story in stacked sections.

**What we measured**
- **Font:** Funnel Display (one family, weights 300–800) for everything. Headline 50px desktop, 35px phone, weight 500. Body 16px, line height 1.6.
- **Colours:** near-black background `#161616` / `#1F1F1F`, white text, soft grey body text `#D2D1D1`, one loud accent: lime `#DDF160`, used only on a few big cards and the contact email.
- **Spacing:** 140px of space above and below each section. Content up to 1400px wide. Cards with large rounded corners (30px).
- **Cursor:** a 10px white dot that follows the mouse. It uses a "difference" blend, which inverts the colour under it (white on dark, dark blue on lime). It eases with a 0.3s delay.
- **Motion:** large text that scrolls sideways across the screen ("Creative agency · Marketing"). Service cards stack on top of each other as you scroll. A "LOADING" screen shows first.
- **Phone:** centred headline, menu collapses into a ☰ button.

**Why it works**
- One font family in a few weights looks confident and tidy.
- Dark background plus one bright accent makes the accent feel like an event, not decoration.
- Generous spacing makes a long page easy to read.
- The cursor is a small, playful detail that costs very little.

**Watch out for**
- The loading screen delays everything. That breaks our 2-second rule.
- No real work appears on the first screen. Their portfolio is a separate page.
- Heavy scroll effects and 3D renders are slow on phones.

**What suits us**
- A bold, single display font and a dark base with **one** signature accent colour.
- Big, confident headline; short supporting line beside it.
- The inverting dot cursor, on desktop only, switched off for touch screens and reduced-motion users. It needs a little JavaScript (about 1 KB).
- Large rounded corners on work tiles.
- Skip: the loading screen, 3D renders, card stacking.

---

## 2. CandidShutters Media (candidshutters.media)

**What it does.** A corporate photo and video house in Gurgaon and Mumbai. The homepage opens on a full-screen background video with a headline over it, then many long text sections.

**What we measured**
- **Fonts:** Playfair Display (an elegant serif, bold, with italic for emphasis) for headlines; DM Sans for body text; Syne for small labels.
- **Colours:** warm beige page `#EAE0CF` / `#F5F0E8`, dark brown-black text `#1A1714`, terracotta accent `#C97048`.
- **Video:** a full-width, muted, looping background video, 600px tall. No poster image (a still frame shown while the video loads), so the first moment is blank.
- **Text:** about 1,600 words on the homepage. The portfolio page opens with paragraphs, not pictures.
- **Phone:** the video sits behind a large block of text and two buttons; floating WhatsApp and chat buttons cover content.

**Why it works**
- Moving footage of real shoots proves "we do this" in one second.
- The warm beige and terracotta palette feels like food and hospitality.
- The serif-plus-italic headline looks premium.

**Watch out for**
- Far too much reading. Text written for search engines, not people.
- Video with no poster image looks broken on slow connections.
- Too many floating buttons on a phone.

**What suits us**
- Motion on the first screen made from our own work.
- A warm, food-friendly palette (beige, terracotta) as a possible direction.
- Always give a video a poster image, and keep it short and small.
- Skip: long paragraphs, stacked statistics, more than one floating button.

---

## 3. Alive Films (alivefilms.in)

**What it does.** A Pune video production company. The homepage is a full-screen showreel with one huge word ("POWERFUL VISUALS") and a floating frosted-glass menu.

**What we measured**
- **Fonts:** Roboto for text, Poppins in places. Headings bold, 72px.
- **Colours:** white and black, deep navy accent `#01334A` for buttons and service cards.
- **Frosted glass menu:** a pill-shaped bar with a 12px blur behind it (`backdrop-filter: blur(12px)`), white at 10% opacity, and a thin white border at 20% opacity. The "Request quote" button sits apart, in solid navy.
- **Text:** about 650 words on the homepage, much lighter than CandidShutters.
- **Phone:** the wide showreel is replaced by portrait clips stacked down the screen. A WhatsApp button and a "Company profile" pill float at the bottom.
- **Inner page:** the photography page opens on a full-bleed photo, then grids of photos. One image was broken during our visit.

**Why it works**
- The work *is* the homepage. You see real footage before any sentence.
- Frosted glass keeps the menu readable over moving footage without a heavy box.
- Phone layout is designed for phones, not just shrunk.

**Watch out for**
- The glass effect barely shows on the plain white sections below; it only pays off over images.
- A full showreel is a big download on mobile data.
- The generic font gives it little personality.

**What suits us**
- Open on work, not words.
- Replace the video with a set of our photos that slowly fade from one to the next (a "crossfade"). It's much lighter than video and suits F&B photography. Can be done in CSS alone.
- Frosted glass menu over the photos, falling back to a solid bar where there's no image.
- A separate, solid-coloured "Start a project" button in the menu.
- Portrait-shaped (tall) images on phones.

---

## Summary: principles to carry forward

1. **Work before words.** Real images on the first screen, then a short headline.
2. **One bold font family, one accent colour.** Confidence comes from restraint.
3. **Warm food-friendly tones** are worth testing against a dark, dramatic base.
4. **Light motion with purpose:** a photo crossfade, a playful cursor. No loading screens.
5. **Frosted glass only where there's an image behind it.**
6. **Phones get their own layout:** tall images, one clear action button.
7. **Short text.** Under 40 words a section (already a hard rule).
