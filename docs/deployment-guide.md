# Deployment Guide

How to get this site from local files to live on `staywarm.ai`. Three stages: GitHub → Vercel → Custom domain.

---

## Prerequisites

Install these once if you don't have them:

- **Git** — [git-scm.com](https://git-scm.com/downloads) (for version control)
- **GitHub CLI** — [cli.github.com](https://cli.github.com/) (makes setup one command instead of clicking through the GitHub UI)
- **Node.js 18+** (optional, for Vercel CLI) — [nodejs.org](https://nodejs.org)

---

## Stage 1 — Push to GitHub

From inside the project directory:

```bash
# Initialize git
git init
git add .
git commit -m "Initial commit: StayWarm.ai landing page"
git branch -M main

# Authenticate with GitHub (first time only)
gh auth login

# Create the GitHub repo AND push in one command
gh repo create staywarm-website --public --source=. --push
```

That's it. The repo will exist at `github.com/<your-username>/staywarm-website`.

### Manual alternative (without gh CLI)

1. Go to [github.com/new](https://github.com/new)
2. Repository name: `staywarm-website`
3. Public, leave checkboxes unchecked
4. Create repository
5. Run locally:
```bash
git remote add origin https://github.com/YOUR-USERNAME/staywarm-website.git
git push -u origin main
```

---

## Stage 2 — Deploy to Vercel

Vercel is the recommended host. Free tier covers this site forever.

### Option A: Vercel dashboard (easiest, no CLI needed)
1. Go to [vercel.com/new](https://vercel.com/new)
2. Sign in with GitHub, authorize Vercel
3. Pick the `staywarm-website` repo, click **Import**
4. Leave all default settings, click **Deploy**
5. Wait ~30 seconds. You'll get a URL like `staywarm-website.vercel.app`

### Option B: Vercel CLI
```bash
npm install -g vercel
vercel login
vercel --prod
```

Vercel auto-detects this as a static site. No `vercel.json` is needed.

### What happens after every git push
Vercel watches the repo. Push to `main`, and Vercel rebuilds and redeploys the site within 30 seconds automatically. Nothing else to manage.

---

## Stage 3 — Custom domain (staywarm.ai)

Assuming the domain is registered with Dynadot, Namecheap, or similar.

### In Vercel
1. Go to your project → **Settings** → **Domains**
2. Type `staywarm.ai` and click **Add**
3. Vercel will show you two DNS records:
   - An `A` record (apex domain)
   - A `CNAME` record for `www`

### In your domain registrar
1. Log in to wherever you bought the domain
2. Find DNS settings or "Manage DNS"
3. Add the exact records Vercel showed (don't change values, copy them exactly)
4. Save

### Wait for propagation
DNS changes can take 5 minutes to a few hours. Most registrars are fast. Vercel will show a green checkmark when the domain is verified.

### SSL/HTTPS
Vercel auto-issues a Let's Encrypt SSL cert as soon as DNS verifies. You don't need to do anything. The site will be live at `https://staywarm.ai`.

---

## Pre-launch checklist

Before announcing the site publicly:

- [ ] Replace **Wistia VSL placeholder** in section 3 of `index.html` with real embed code
- [ ] Replace **Calendly placeholder** in section 13 with real Calendly inline embed
- [ ] Decide on **testimonial strategy** — replace placeholders with real beta quotes, anonymize, or remove (see CLAUDE.md)
- [ ] Add **favicon** — replace the favicon placeholder in `<head>` (use `/favicon.ico` or `/icon.png` at the repo root)
- [ ] Add **Open Graph image** — create a 1200×630 image (`og.png`) and add `<meta property="og:image">` tag
- [ ] Set up **analytics** — recommend Plausible or PostHog, or Google Analytics 4
- [ ] Test the site on **a real mobile device** (not just browser dev tools)
- [ ] Test the **Calendly booking flow** end-to-end with a fake email
- [ ] Confirm **WhatsApp Business API** approval is in place for the live demo
- [ ] Verify **PDPA-compliant Privacy Policy and Terms** are linked in the footer (currently `#` placeholders)
- [ ] Make sure the **Cancel anytime** and **30-day refund** policies are documented somewhere reachable

---

## Future enhancements (post-launch)

When you're ready, consider:

- **Sitemap and robots.txt** — for SEO
- **Schema.org markup** — Organization + Product schema in `<head>`
- **GA4 or Plausible tracking** — measure conversion rate from visit to demo booking
- **Conversion tracking** — connect Calendly bookings as events
- **A/B test framework** — try alternate headlines once you have traffic
- **CSP headers** — Content Security Policy via `vercel.json`
- **Custom 404 page** — currently shows Vercel's default

---

## Rolling back a bad deploy

If something breaks after a push:

```bash
# Find the last good commit
git log --oneline

# Revert to it
git revert <commit-hash>
git push
```

Or in Vercel dashboard: Deployments tab → click any previous deployment → **Promote to Production**.

---

## Local development

To preview the site locally before pushing:

```bash
# From inside the project directory
python3 -m http.server 8000
```

Visit `http://localhost:8000` in your browser. Edit `index.html`, refresh the page.

Or use any other static server: `npx serve`, `php -S localhost:8000`, etc.
