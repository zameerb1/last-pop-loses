# DEXA·Atlanta — Coming Soon Site

Static coming-soon site for a whole-body DEXA body-fat scan service, offered as
part of a physician-led care plan. Lives in `dexa-scan/` so it can share this
repository without touching the game at the repo root.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Coming-soon landing: what the scan is, pricing (market-matched), FAQ |
| `learn.html` | Deep-dive one-pager: how DEXA works, report contents, safety, who it's for |
| `reserve.html` | Waitlist registration — reserves a founding-price ($75) spot for the first scan days |
| `thanks.html` | Post-submission confirmation |

## Pricing (researched July 2026, Atlanta market)

- DexaFit Atlanta (Chamblee): **$99**/scan
- Live Lean Rx Atlanta (Sandy Springs): **$75**/scan, $60 on flash sales
- Hospital-based DEXA: $150–$400
- National wellness-clinic range: ~$40–$200 (e.g., BodySpec from $45 in its cities)

Site prices: **$99 standard**, **$75 founding price** for waitlist reservations.

## Deploying to Netlify

The repo root `netlify.toml` sets `publish = "dexa-scan"`, so the DEXA site is
served at the site root.

**Option A — connect the repo (recommended, ~2 minutes):**
1. app.netlify.com → *Add new site* → *Import an existing project* → GitHub →
   pick `zameerb1/last-pop-loses`.
2. Choose the deploy branch. Netlify reads `netlify.toml` automatically
   (no build command needed — it's a static site).
3. Deploy. Then set a nicer name under *Site configuration → Change site name*
   (e.g., `dexa-atlanta.netlify.app`).

**Option B — CLI with a personal access token:**
1. Create a token at app.netlify.com → User settings → Applications →
   *New access token*.
2. `npx netlify-cli deploy --dir dexa-scan --prod --auth <TOKEN> --site <SITE_ID>`
   (or `npx netlify-cli sites:create` first).

## Waitlist form (Netlify Forms)

The reservation form uses **Netlify Forms** — no backend needed. After the first
deploy, submissions appear under *Forms → dexa-waitlist* in the Netlify
dashboard (100 free submissions/month on the free tier).

Recommended: *Forms → Form notifications → Add notification → Email* so each
registration is emailed to you instantly.

## Analytics

Pick one:

- **Netlify Analytics** (easiest, $9/mo): enable on the site dashboard.
  Server-side — no code changes, immune to ad blockers, shows pageviews,
  visitors, and top pages.
- **Google Analytics 4** (free): create a GA4 property, paste the gtag.js
  snippet into the `<head>` of each page (a placeholder comment marks the spot
  in `index.html`).
- **GoatCounter / Plausible** (privacy-friendly): one-line script, same spot.

Netlify Forms itself gives you the conversion number (visitors → registrations)
regardless of which analytics you choose.
