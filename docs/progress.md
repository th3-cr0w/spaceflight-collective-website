# The Spaceflight Collective website: progress log

Last updated: 9 Dec 2026, end of step 1 (first page running locally)

**How to use this file:** paste it into a new chat and say "Continue the Spaceflight Collective website from this log." It holds every decision and where we stopped.

Full design doc: https://claude.ai/artifact/XXqhWWSmYWoYQRYXZyRk9p

---

## 1. The project in one paragraph

A showcase website for The Spaceflight Collective: the start of a marketing agency with a strength in photography and video. F&B is the niche; open to all consumer-facing brands. Audience: founders and marketing leads at Indian brands, Delhi first, then nationwide; mostly business-minded Gen Z and millennials. English only. Tone: vibrant, not flippant. **Learning is the priority:** Rishabh is learning web design basics and AI agents (Level 0 and Level 1) while building it. Keep things moving toward a working site.

## 2. Decisions made

**Positioning and content**
- Brand work leads. Work visible within 3 seconds of landing ("the 3-second test").
- Spaceflight Productions work and client names (e.g. Olive Garden, PF Chang's) may appear, credited "Shot by Spaceflight Productions".
- Services, shown as interactive panels (not text boxes): F&B photography; product photography; brand films and short social video; design (menus, packaging, social creatives). Below them, "We also do": campaign and creative direction; social content strategy. No "coming soon" label.
- Work shown in context: on a Zomato/Swiggy tile, menu, billboard, Instagram grid.
- Client logo strip, slowly scrolling.
- New visual identity and a **new logo**, designed from scratch (separate from Productions' black-and-white Hanken Grotesk style).

**Getting from interest to action**
- "Start a project" button visible at all times on mobile.
- Form, 5 fields, under a minute: name, brand, what you need (tap chips), budget, email or phone.
- Budget bands: up to ₹50k, ₹50k–1L, ₹1L–2L, ₹2L–4L, ₹4L+.
- Thank-you message promises a reply within one working day.
- WhatsApp button next to the form, with a pre-written first message.

**Look and motion**
- Liked: Instrument, Wolff Olins, Olya Black (client names on work), Quantum Strategy (client strip), Snog Productions (logo burst, later).
- Disliked: Freshmilk, Bambuk Studio, Ueno, Loud Mob Media (too slow, too much animation, too much text, or too busy).
- Light motion only for now, built so heavier motion can be added later.
- Speed is a feature.

**Hard rules (the reviewer checks these later)**
- Main content shown in 2.0 s or less on mobile; Lighthouse mobile performance 90+.
- Homepage first load 1.5 MB or less; JavaScript 50 KB or less.
- Headline plus work visible without scrolling (1 tile on phone, 3 on desktop).
- "Start a project" reachable at every scroll position on mobile.
- Lighthouse accessibility 95+; every image has alt text.
- No transition over 400 ms; respect reduced-motion settings.
- Section text 40 words or less.
- No broken links; the form works.

**Tech**
- Astro (static site), hosted on Cloudflare Pages (free tier), code on GitHub.
- Form: a Cloudflare Pages Function emails each enquiry; Cloudflare Turnstile blocks spam.
- Analytics: Cloudflare Web Analytics (no cookies).
- **No paid sign-ups or billing without Rishabh's explicit consent.**
- No domain yet. The site will live on a free `pages.dev` address until one is booked.

**Agent approach**
- Build with Claude Code subagents (approach A). Later, rebuild the reviewer loop by hand with the Agent SDK (approach B) to learn more. n8n rejected for this.
- Team of five: Lead, Designer, Copywriter, Builder, Reviewer. The reviewer only checks and never fixes. 3 failed rounds, then the problem goes to Rishabh.
- Rishabh approves at 4 gates: identity, words, preview, launch.

## 3. Learning path and progress

| Step | What gets built | Status |
| --- | --- | --- |
| 0. Set up | Tools installed, project folder | Done |
| 1. Level 0: first page | One agent builds a plain page; first save point; GitHub; live on pages.dev | In progress: page running locally |
| 2. Level 0: define done | Hard rules as check scripts | Not started |
| 3. Level 1: the team | Five agent files; identity and new logo (gate 1) | Not started |
| 4. Level 1: the loop | Copy, build and review loop on the homepage (gates 2 and 3) | Not started |
| 5. Finish v1 | Project, contact and privacy pages; form; analytics | Not started |

## 4. Rishabh's setup

- Windows; logged in as `Administrator`. Computer name RITWIJ-ENVY.
- Git Bash (Git for Windows), Node v26.15.0, npm 11.21.3.
- VS Code with the Claude Code extension; VS Code terminal set to Git Bash.
- Project folder: `C:\Users\Administrator\Projects\spaceflight-collective` (`~/Projects/spaceflight-collective` in Git Bash).
- Personal rules file: `~/.claude/CLAUDE.md` ("how to work with me" and the paid-services rule). Project rules file: `CLAUDE.md` in the project folder (what the site is and its rules).
- GitHub account exists (`th3-cr0w`). No Cloudflare account yet.

## 5. What exists in the project now

- Astro (version 7) minimal starter, installed.
- `src/pages/index.astro`: first homepage draft with a header ("The Spaceflight Collective" plus an orange "Start a project" button), a headline ("Photos and films that make people hungry for your brand."), and six coloured placeholder tiles (2 columns on phones, 3 on laptops). Plain HTML and CSS; the built site ships **0 JavaScript**.
- Rishabh changed the accent colour and edited text by hand.
- `AGENTS.md` came from Astro's starter (Astro's notes for AI agents).
- **Not yet done:** Git save point (no `git init` or commit yet), GitHub repo, Cloudflare.

## 6. Concepts covered so far

- Astro builds the site; Cloudflare hosts it and runs small extras (form, spam check, analytics).
- HTML = structure, CSS = look, JavaScript = behaviour (restaurant analogy: menu and layout, interior design, staff).
- Terminal basics: `mkdir`, `cd`, `code .`, `~` = user folder; the prompt line shows the folder you're in.
- `CLAUDE.md` levels: personal (all projects) vs project (this folder only). Put each rule at the level where it's true.
- Project files: `package.json`, `package-lock.json`, `node_modules/`, `.gitignore`, `public/`, `src/pages/`, `dist/` (the built site).
- An `.astro` file: data between `---` lines, then HTML, then `<style>` CSS.
- Design token: one value reused everywhere (`--accent`).
- Dev server: preview at `http://localhost:4321`, updates when you save.
- The agent checked its own work by measuring (counted scripts in a real build). That's the reviewer loop in miniature.

## 7. Gotchas met (and fixes)

- Pasted command failed with `$'\302\220mkdir'`: a hidden character came along in the copy. Retype the command or delete the first character.
- `~Projects` (no slash) made a folder literally named `~Projects`. It must be `~/Projects`.
- Claude Code said "working in your home folder": that VS Code window had no folder open. Use the window with the project folder open.
- No Claude icon: use `Ctrl+Shift+P` → "Claude Code", or reload the window.
- Claude Code ran commands without asking: the permission mode was on auto. **Set it to "Ask before edits"** while learning.
- "Cannot edit in read-only editor": that was the change preview (diff) opened from the chat. Open the real file from the Explorer or with `Ctrl+P`.

## 8. Open items

- Domain, enquiry email address and WhatsApp number (needed before launch only).
- Real images and video (Rishabh will share access later).

## 9. Next step

Finish step 1:
1. First save point: `git init` and a first commit, with Rishabh reading what gets saved.
2. Create a GitHub repo and push the code.
3. Create a free Cloudflare account and connect the repo to Cloudflare Pages, so the site goes live on a `pages.dev` address and redeploys on every push.
