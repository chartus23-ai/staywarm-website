# Decisions Log

A record of important decisions made during the founding chat. Each entry: what was decided, what alternatives were considered, and why this won. Check here before reopening any of these debates.

---

## Brand & naming

### Business name: StayWarm.ai
**Decision:** Use StayWarm.ai as the brand name and `.ai` domain.

**Alternatives considered:**
- Replai (reply + AI)
- SalesResponder.ai
- HotReply.ai
- RespondTrue.ai
- NoneLost.ai
- BookSolid.ai
- FirstUp.ai (5x more expensive domain)

**Why StayWarm.ai won:**
- "Keeping leads warm" is real sales language
- Positive framing (vs NoneLost.ai's loss-framing)
- Two simple syllables, cleanly written
- Reads naturally as a domain
- Less likely to be confused with category competitors

---

### Tagline: "Stay warm. Never go cold."
**Decision:** Use this two-beat tagline.

**Alternatives considered:**
- "Keep Every Lead Warm"
- "Never Let Leads Go Cold"

**Why it won:**
- Mirrors the brand name
- Two-beat rhythm (promise + pain removal)
- Flexible — either half works alone
- Most memorable of the three options

---

## Pricing

### Three tiers at parity with category competitor
**Decision:** RM 389 / RM 500 / RM 5,000 (Starter / Growth / Scale)

**Alternatives considered:**
- Lower pricing: RM 350 / RM 480 / RM 4,500

**Why parity won:**
- Cheaper signals "worse," not "better"
- Permanent low pricing is hard to escape later
- Saves margin for the 30-day guarantee refunds and white-glove onboarding
- Forces competition on brand, speed, guarantee — not price

### Founding pricing: first 50 (not 100)
**Decision:** Limit Founding Customer offer to first 50 (was first 100).

**Why:**
- Stronger urgency
- Easier to deliver white-glove onboarding for 50
- Better signal of exclusivity
- 50 is enough to build initial case studies

### Standard Starter price: RM 389 (not RM 383)
**Decision:** Round to RM 389 for cleaner messaging.
- Savings line reads: "Save RM 190/mo" (389 - 199 = 190)

---

## Landing page design

### Hero version: dark navy with ember gradient accents
**Decision:** Use the dark hero (v3 in our chat) over alternative light versions.

**Alternatives considered:**
- Light cream hero with calm noun-phrase headline ("The sales agent that never lets a lead go cold")
- Light hero matching the PulseGrid reference template
- Long fear-based headline ("Never lose another customer because you couldn't reply in time")

**Why dark navy won:**
- More confident, bolder first impression
- The ember gradient on accent words ("Closing Sales", "AI Employee") pops harder against dark
- Creates rhythm with the cream body sections
- Founder's explicit preference after comparing all three

### Hero copy locked
**Headline:** "Stop Losing Leads. Start *Closing Sales* with an *AI Employee*."
**Sub:** "Our AI Sales Agent works 24/7 across WhatsApp, Instagram, and Messenger to qualify leads, handle objections, and book appointments. Built for SMEs to scale customer relationships without adding headcount."
**Badge:** "**Built with you.** Results in 30 days. Or you don't pay."

Don't change without explicit ask.

### Industries: rotating carousel, not static row
**Decision:** Use a horizontal CSS marquee that scrolls 12 industry pills infinitely.

**Why:** More dynamic than a static row, lets us show 12+ industries in limited space, suggests motion and activity.

### Pain point illustrations: custom SVG, not photos
**Decision:** Hand-built inline SVG illustrations.

**Why photos were rejected:** Initial Unsplash photo IDs returned mismatched images (literally Twitter/YouTube logos). Custom SVGs are guaranteed to render, fully brand-aligned, lightweight, and depict the pain meaningfully.

**SVG approach:** Use official Simple Icons paths for WhatsApp and Messenger, geometric construction for Instagram. Defined as `<symbol>` for reusability, referenced via `<use>`.

---

## Content decisions

### Founder/About-Us section: REMOVED
**Decision:** Remove the founder portrait + story section.

**Why:** Founder didn't want a personal section on the launch page. Keep the page product-focused.

### Multi-language claims: REMOVED
**Decision:** Remove references to Bahasa Malaysia, Mandarin, and Manglish from copy and exclusive features.

**Why:** Avoid making claims about language fluency that may not hold up under scrutiny.

### Testimonials: PLACEHOLDER with warnings
**Decision:** Include 3 testimonial cards with fake names (Sarah Lim, David Chen, Dr. Priya Sharma) but mark each with a visible orange dashed warning box.

**Why the placeholders are visible:** The founder needs to either:
- Replace with real beta customer quotes (best)
- Anonymize to "A clinic owner in KL" etc. (acceptable)
- Remove entirely until real ones exist (safest)

**Don't launch with the fake names** — PDPA/consumer-protection risk.

### Sample testimonial quote (Ahmad Razak, Fitness First KL): REMOVED
This one was specifically about Bahasa Malaysia language support, so it was removed when the language claims were removed.

### "Get Started Now" buttons: REMOVED
**Decision:** All CTAs route to "Book a Demo." No self-serve signup buttons at launch.

**Why:** For the first 50 customers, the founder wants to personally onboard each one. Removing self-serve forces a demo conversation first.

---

## Tech stack

### Site framework: vanilla HTML/CSS/JS (no framework)
**Decision:** Single-file `index.html`, no build step.

**Why:**
- Fast to ship (no dev environment needed)
- Easy for the founder to edit without dev tools
- Deploys anywhere static
- Loads in <1 second
- No npm dependencies to maintain

### Future stack (for the actual app, not this site)
- n8n self-hosted on AWS Singapore (instead of LangChain — n8n won for solo-founder leverage and pre-built integrations)
- Claude API or OpenAI API for the AI agent
- Supabase for database
- Vercel for app frontend hosting
- Stripe for billing
- 360dialog for WhatsApp Business API access

### Why n8n over LangChain
- Visual workflow editor (faster iteration for solo founder)
- 400+ pre-built integrations vs writing every one
- Customers could eventually see/tweak their own flows
- Self-hostable for PDPA compliance

---

## Things explicitly NOT in scope yet

These were discussed but deferred:
- Reseller / white-label program (planned for Year 2)
- Add-on services like conversion optimization (deferred to keep launch focused)
- Pay-per-conversation pricing (rejected — flat-rate is simpler)
- Free trial (rejected — 30-day guarantee replaces this and filters tire-kickers)
- Founder bio template (founder declined to include)
