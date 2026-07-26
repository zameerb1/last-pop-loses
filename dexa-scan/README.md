# KayaDexa — Coming Soon Site

Coming-soon site for **KayaDexa**, a whole-body DEXA body-composition scanning
service in Thiruvananthapuram, Kerala. Lives in `dexa-scan/` so it can share
this repository without touching the game at the repo root.

**Live:** https://kayadexa.netlify.app (custom domain: mybodymap.in, pending
registration — see below).

## Pages

| File | Purpose |
|---|---|
| `index.html` | Single-page site: hero, what the scan measures, DEXA vs smart scales, pricing, waitlist form, FAQ |
| `thanks.html` | Post-submission confirmation |

## Pricing shown on the site

- Single scan: **₹2,999**
- Founding offer (waitlist, first 50 slots): **₹2,499**, price locked one year
- Progress pack (3 scans): **₹7,499**

Market reference (researched July 2026): Aarthi Scans Trivandrum ₹2,750
(bone-focused DEXA), metro body-composition services ₹2,500–₹4,000
(Bengaluru/Chennai), ₹3,999 in Delhi NCR; typical Indian DEXA range
₹1,800–₹3,500.

## Waitlist form (Netlify Forms)

The form (`waitlist`) posts to Netlify Forms — no backend. Submissions appear
under *Forms* in the Netlify dashboard; an email notification to the site owner
fires on every submission. Free tier: 100 submissions/month.

## Analytics (GoatCounter)

The pages include a GoatCounter snippet pointing at
`kayadexa.goatcounter.com`. To activate it, create a free account at
goatcounter.com and claim the site code `kayadexa` — counting starts
automatically once claimed. Netlify Analytics ($9/mo, server-side) remains an
alternative that needs no code.

## Custom domain: mybodymap.in

Neither Netlify nor Vercel registers `.in` domains, so buy it at any Indian
registrar (GoDaddy, BigRock, Hostinger, Namecheap — typically ₹500–₹900/year).
The Netlify side is already configured; after purchase, at the registrar set
the domain's **nameservers** to the Netlify DNS nameservers listed on the
site's *Domain management* page (or run
`netlify api getDnsZones` to see them). HTTPS provisions automatically once
DNS propagates.

## Deploying

The repo root `netlify.toml` publishes `dexa-scan/`. Deploy with:

```
netlify deploy --prod --no-build --dir dexa-scan
```

(The site is linked to the `kayadexa` Netlify site in "drsameerb's team".)
