# StayWarm.ai — Brand Guidelines

Everything needed to make new pages, marketing assets, social posts, product UI, or anything else that carries the brand without drifting from the system.

---

## Brand essence

### The name
**StayWarm.ai** — a real English idiom that already means "keep leads warm" in sales speak. The name does brand work for free: it tells you the promise, the category, and the feeling all at once. Always lowercase in the wordmark.

### Tagline
**Stay warm. Never go cold.**

Two beats. First half: the promise. Second half: the pain it removes. Use either half on its own when space is tight.

### Mission
*To make sure no business ever loses a customer because they couldn't reply in time.*

### One-line description
StayWarm.ai is an AI sales agent that replies to your leads instantly across WhatsApp, Instagram, Messenger, and more — qualifying prospects, handling objections, and booking appointments 24/7 so no lead ever goes cold.

### Brand personality
Think of StayWarm.ai as a *thoughtful, fast, slightly editorial* teammate. Not a corporate enterprise tool. Not a quirky chatbot. A warm, capable colleague who knows what they're doing and never makes you feel small for asking.

On a spectrum:
- Warm, not cold
- Confident, not loud
- Editorial, not corporate
- Human, not robotic
- Plainspoken, not jargon-y

---

## Color system

### Primary palette

| Token | Hex | Use |
|-------|-----|-----|
| **Ink** | `#0F172A` | Body text, primary buttons, dark sections |
| **Ink Soft** | `#1E293B` | Secondary text on light backgrounds |
| **Ink Muted** | `#475569` | Body copy, descriptions |
| **Ink Fade** | `#94A3B8` | Helper text, captions |
| **Cream** | `#FFF8F0` | Default page background |
| **Cream Warm** | `#FFF1E0` | Section backgrounds, secondary cards |
| **Night** | `#0A0E1A` | Hero background, deep contrast moments |

### Ember gradient (the brand signature)

| Token | Hex | Use |
|-------|-----|-----|
| **Ember 50** | `#FFF1E6` | Soft tinted backgrounds, badges |
| **Ember 100** | `#FFE6BF` | Subtle highlights, soft fills |
| **Ember 200** | `#FFCFA1` | Hover backgrounds |
| **Ember 300** | `#FFB07A` | Gradient mid-tone |
| **Ember 500** | `#FF7849` | **Primary accent**, links, CTAs on dark |
| **Ember 700** | `#D63D14` | Gradient endpoint, intense accents |
| **Ember 900** | `#8A2207` | Icon strokes on light orange |

### The ember gradient
The signature brand gradient runs:
`#FFB07A → #FF7849 → #D63D14`

```css
background: linear-gradient(135deg, #FFB07A 0%, #FF7849 50%, #D63D14 100%);
```

Use sparingly — for the logo orb, key CTA buttons, big numbers, and emotional accent words in headlines. If everything is a gradient, nothing is.

### Color rules

**DO:**
- Default to cream backgrounds, not white
- Use ink as the primary text color, not pure black
- Reserve ember 500/700 for accents, CTAs, and emotional moments — never for body text
- Use the ember gradient on the logo orb, big numbers, and primary headlines' accent words

**DON'T:**
- Don't use pure white backgrounds for content sections — cream warmth is the brand
- Don't use the ember gradient on body text
- Don't introduce greens, purples, or blues without a deliberate brand reason

---

## Typography

### Type stack

- **Plus Jakarta Sans** — primary sans-serif. Wordmark, headlines, body, UI. Weights: 400, 500, 600, 700, 800.
- **Fraunces** — display serif. *Italic only.* Used for accent words, eyebrow labels, big numbers, emotional moments. Weights: 400i, 500i, 600i.

Both loaded from Google Fonts. Never use system fonts as a substitute.

### Type scale

| Role | Size | Weight | Letter-spacing |
|------|------|--------|----------------|
| H1 (Hero) | 40–84px responsive | 800 | -3.5px |
| H2 (Section) | 32–56px responsive | 700 | -2px |
| H3 (Card title) | 22–30px | 600 | -1px |
| Body L | 18–22px | 400 | -0.2px |
| Body M | 15–17px | 400 | 0 |
| Body S | 13–14px | 400 | 0 |
| Eyebrow | 16px italic | 400 (Fraunces) | +0.3px |
| Caption | 11–12px UPPERCASE | 600 | +1.5px |

### Typography rules

**The wordmark:** always lowercase, `staywarm` bold (700), `.ai` medium (500) and ember-500 colored, letter-spacing -3px.

**Headlines:** Plus Jakarta Sans bold by default. Use **one or two** Fraunces-italic accent words per headline (e.g. *"Closing Sales"* or *"business growth"*) with the ember gradient fill on those accent words.

**Eyebrows** (small italic labels above headlines): Always Fraunces, italic, ember 500, sentence case.

**Body copy:** Plus Jakarta Sans regular (400). Color ink-muted (`#475569`).

**Never** use Fraunces for body text. **Never** use it upright (non-italic). It's an italic accent face only.

---

## Voice & tone

### Voice principles

**Warm.** Talk like a helpful friend who happens to know this stuff cold. Never like a corporate marketing brief.

**Plainspoken.** No "leverage synergies" or "best-in-class enterprise solutions." Use the words your customer would use.

**Confident, not boastful.** Show, don't shout. "Replies in under 30 seconds" beats "the world's fastest AI sales agent."

**Specific.** Numbers beat adjectives. "Live in 48 hours" beats "fast onboarding."

**Honest.** If we're new, we say new. If a feature isn't ready, we say so.

### Word choices

**Use:**
- "lead", "customer", "your business"
- "reply", "respond", "answer"
- "warm", "cold", "stay warm", "go cold"
- "book", "qualify", "follow up"

**Avoid:**
- "leverage", "synergize", "ecosystem"
- "AI-powered" (everyone says this — show, don't claim)
- "revolutionary", "game-changing", "disruptive"
- "users" when you mean "customers" or "leads"
- "chatbot" — we're a sales agent, not a chatbot

### Headline patterns that work

- **Two-beat rhythm:** *"Stay warm. Never go cold."*
- **Promise + accent:** *"Stop losing leads to **slow replies**"*
- **Statement + payoff:** *"Stop Losing Leads. Start Closing Sales with an AI Employee."*

---

## Components

### Buttons
- **Primary CTA:** ink background, cream text, 999px radius, 14×26px padding. Hover: ember-500 background, lift -2px.
- **Secondary (Ghost):** transparent, ink text, 1.5px ink border. Hover: ink fill, cream text.
- **Ember gradient CTA:** for high-conversion moments — uses the ember gradient with a strong glow shadow.

### Cards
- White or cream background, 1px ember-tinted line border, 24px radius, 32–40px padding.
- Hover (interactive cards): lift -4px, ember-200 border, ember glow shadow.

### Borders > shadows
The brand prefers visible borders + cream backgrounds over heavy shadows. Reserve the strong "ember glow" shadow for the most important hover states.

### Radius scale
- 10px — inline pills, small badges
- 16px — floating badges
- 24px — standard cards
- 32px — section containers, hero blocks
- 999px — buttons, tags, status dots

---

## Motion

- **Easing:** `cubic-bezier(0.16, 1, 0.3, 1)` — gentle ease-out
- **Duration:** 200–400ms for UI, 4–6s for ambient (orb floating, pulse)
- **Use sparingly:** card hovers, status pulses, ember orb float, message-in animations
- **Don't animate:** body text reveals on scroll, section headlines

---

## Do's and don'ts

**Do:**
- Use cream backgrounds, not white
- Pair ink (dark) sections with ember accents
- Use Fraunces italic on accent words in headlines
- Keep the wordmark lowercase always
- Use specific numbers ("under 30 seconds") over vague claims ("fast")

**Don't:**
- Use pure white backgrounds for content sections
- Apply the ember gradient to body text
- Add purple, green, or blue gradients to the system
- Use generic "AI brain / robot hand" stock imagery
- Write corporate jargon
- Stretch or recolor the logo orb
