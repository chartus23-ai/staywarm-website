# CLAUDE.md — StayWarm.ai Project Context

> This file is auto-loaded by Claude Code when working in this repo. It contains everything you need to pick up where the founder left off in a prior chat session.

---

## What this project is

**StayWarm.ai** is an AI sales agent for Malaysian SMEs that replies to every WhatsApp, Instagram, and Messenger lead in under 30 seconds, 24/7 — qualifying prospects, handling objections, and booking appointments automatically.

The site is a **single-page marketing site** (`index.html`) built to convert SME owners into booked demos. It's the launch site for an actively pre-launch business.

## Current state of the project

- **Pre-launch.** Targeting launch within ~1 week of when the founder picked this up.
- **Solo founder.** Charlie Tay, based in Malaysia. No team yet.
- **The landing page is design-complete** but needs deployment, real testimonials, and live integrations (Wistia VSL + Calendly).

## What the founder needs help with next

In priority order:

1. **Push this repo to GitHub** as `staywarm-website` (public repo)
2. **Deploy to Vercel** (founder's preferred host based on chat)
3. **Connect the `staywarm.ai` domain** with DNS records
4. **Replace embed placeholders** — Wistia VSL in section 3, Calendly in section 13
5. **Handle the testimonial situation** (see "Pending decisions" below)

## Tech stack

- **HTML, CSS, vanilla JS** — no framework, no build step
- **Single-file architecture** — everything lives in `index.html` (HTML + inline CSS + inline SVG)
- **Fonts:** Plus Jakarta Sans (sans) + Fraunces italic (serif accents), via Google Fonts
- **No dependencies, no npm install needed** — opens straight in any browser
- **Future infrastructure** (planned, not built): n8n on AWS Singapore, Supabase, Stripe, WhatsApp Business API via 360dialog, Claude or OpenAI API for the AI agent itself

## Key files in this repo

```
staywarm-website/
├── CLAUDE.md                ← you are here
├── README.md                ← public-facing repo README
├── .gitignore
├── index.html               ← the entire landing page
└── docs/
    ├── brand-guidelines.md  ← colors, fonts, voice, do's and don'ts
    ├── business-profile.md  ← product, pricing, target market, mission
    ├── content-strategy.md  ← headline rationale, copy decisions, FAQ logic
    ├── deployment-guide.md  ← GitHub + Vercel + DNS step-by-step
    └── decisions-log.md     ← record of key decisions made in the founding chat
```

Read whichever doc is relevant to the task at hand. Don't load all of them by default.

## Brand quick-reference

- **Name:** StayWarm.ai (lowercase wordmark)
- **Tagline:** Stay warm. Never go cold.
- **Mission:** Make sure no business ever loses a customer because they couldn't reply in time.
- **Voice:** Warm, plainspoken, confident — never corporate or robotic
- **Primary colors:**
  - Ink `#0F172A` (text, dark sections)
  - Ember gradient `#FFB07A → #FF7849 → #D63D14` (accents, CTAs)
  - Cream `#FFF8F0` (default background)
- **Type system:** Plus Jakarta Sans for everything, Fraunces italic for accent words only

Full brand details in `docs/brand-guidelines.md`.

## Pricing structure (locked in chat)

| Tier | Standard | Founding (first 50 only) |
|------|----------|--------------------------|
| Starter | RM 389/mo | RM 199/mo for life |
| Growth | RM 500/mo | RM 250/mo for first 6 months |
| Scale | RM 5,000/mo | Full price (no discount) |

All plans: unlimited conversations, no contracts, 30-day money-back guarantee.

## Pending decisions the founder needs to make before launch

1. **Testimonials** — there are 3 placeholder testimonials in `index.html` with fake names (Sarah Lim, David Chen, Dr. Priya Sharma). These have dashed orange warning boxes under them. Options:
   - Get 3 real beta customers and replace with their real quotes + names (best)
   - Anonymize ("A clinic owner in KL", "A spa owner in Penang") — acceptable
   - Remove all 3 testimonials until real ones exist — safest
   - **DO NOT launch with the placeholder names as-is** — PDPA risk

2. **Wistia VSL embed** — placeholder in section 3 of `index.html`, needs replacing with real Wistia embed code once the founder records the demo video

3. **Calendly embed** — placeholder in section 13, needs Calendly inline embed snippet pasted in

4. **Domain registration** — `staywarm.ai` was being checked at chat end, founder should confirm it's secured before deploying

## Important context that won't be obvious from the code

- **The founder originally considered "NoneLost.ai" and other names** before settling on StayWarm.ai. The brand identity is finalized.
- **The hero section design was deliberately chosen** (dark navy background with ember gradient accents on "Closing Sales" and "AI Employee" in the headline). Don't switch to a light hero — the founder explicitly preferred this version after seeing alternatives.
- **The trust strip is a rotating marquee carousel**, not a static row of pills. It pauses on hover.
- **The 3 pain-point cards have custom inline SVG illustrations.** These were hand-built after Unsplash photo attempts failed. Don't replace with photos unless explicitly asked.
- **Bahasa Malaysia / Mandarin language support was deliberately removed** from the copy. Don't add it back unless asked.
- **The "About us / Founder story" section was deliberately removed** — the founder didn't want a personal portrait section on the launch page. Don't add it back unless asked.

## Conventions in this codebase

- **Indentation:** 2 spaces, consistently
- **CSS:** Custom properties (CSS variables) defined in `:root` at the top of the `<style>` block. Always use the variables, never hardcode hex values
- **Responsive:** Mobile breakpoint at 980px, small mobile at 520px (see media queries near the bottom of the `<style>` block)
- **Sections numbered with comments** like `<!-- 6: PAIN POINTS -->` — preserve these when editing so navigation stays clear
- **No external JS dependencies** — keep it that way. Vanilla JS only.
- **Image assets are inline SVG**, not external files. Edit them directly in the markup.

## Before making any visual/copy changes

1. Check `docs/brand-guidelines.md` to make sure the change respects the brand system
2. Check `docs/decisions-log.md` to see if this decision was already debated and resolved
3. If unsure, ask the founder before changing things — they spent real time getting it right

## Working tips for Claude Code

- The site renders correctly with `python3 -m http.server 8000` from this directory — useful for previewing local changes
- The file is ~76KB / ~1900 lines — large but a single file, so use targeted edits not full rewrites
- All copy edits should be made in plain prose first, then committed. Don't auto-rewrite the founder's wording without asking
- The Anthropic skills system isn't relevant here — this is a simple static site project
