# StayWarm.ai

The AI sales agent for Malaysian SMEs that replies to every WhatsApp, Instagram, and Messenger lead in under 30 seconds — 24/7.

🌐 **Live site:** [staywarm.ai](https://staywarm.ai) *(pending deployment)*

---

## About

Marketing site for StayWarm.ai. Single-file HTML with inline CSS and SVG illustrations — no build step, no framework, deploys anywhere static hosting is supported.

**Stack:** HTML, CSS, vanilla JS · **Fonts:** Plus Jakarta Sans + Fraunces (Google Fonts) · **Recommended hosting:** Vercel

## Local preview

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Or just open `index.html` directly in any browser.

## Documentation

This repo includes comprehensive context for working with Claude Code. Read whichever doc matches your task:

- **[CLAUDE.md](./CLAUDE.md)** — Project orientation, auto-loaded by Claude Code. Start here.
- **[docs/brand-guidelines.md](./docs/brand-guidelines.md)** — Colors, fonts, voice, do's and don'ts
- **[docs/business-profile.md](./docs/business-profile.md)** — Product, pricing, target market, mission
- **[docs/content-strategy.md](./docs/content-strategy.md)** — Section-by-section copy rationale
- **[docs/deployment-guide.md](./docs/deployment-guide.md)** — GitHub + Vercel + custom domain setup
- **[docs/decisions-log.md](./docs/decisions-log.md)** — Record of design and content decisions

## Brand

- **Tagline:** Stay warm. Never go cold.
- **Mission:** Make sure no business ever loses a customer because they couldn't reply in time.
- **Founder:** Charlie Tay

## Deployment

See [`docs/deployment-guide.md`](./docs/deployment-guide.md). TL;DR: push this repo to GitHub, import to Vercel, point `staywarm.ai` DNS at Vercel. Three commands and a five-minute DNS change.

## Pre-launch checklist

Before announcing publicly:

- [ ] Replace Wistia VSL placeholder (section 3)
- [ ] Replace Calendly placeholder (section 13)
- [ ] Handle the 3 placeholder testimonials (replace, anonymize, or remove)
- [ ] Add favicon and Open Graph image
- [ ] Connect analytics
- [ ] Test on a real mobile device
- [ ] Publish Privacy Policy and Terms of Service

See [`docs/deployment-guide.md`](./docs/deployment-guide.md) for the full checklist.
