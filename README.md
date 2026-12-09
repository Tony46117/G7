# Elite Epoxy Solutions

Single-page site for **Elite Epoxy Solutions**, an epoxy flooring and resin surface
installer in Kenya. Static HTML/CSS/JS, no build step, deployed to Cloudflare
Workers (static assets).

- **Phone:** 0751 934 450 → `tel:+254751934450`
- **WhatsApp:** `https://wa.me/254751934450` (pre-filled quote request on every CTA)

## Structure

```
index.html      Page markup, SEO meta, JSON-LD
styles.css      Design system and responsive layout
script.js       Nav, scroll reveal, gallery filter, lightbox, FAQ accordion
assets/*.webp   Optimised project imagery
wrangler.jsonc  Cloudflare Workers static-asset config
```

## Local preview

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy

```bash
CLOUDFLARE_API_TOKEN=... CLOUDFLARE_ACCOUNT_ID=... npx wrangler deploy
```

Live at <https://elite-epoxy-solutions.tgitau088.workers.dev>.
