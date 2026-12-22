# oblongata.co

The Oblongata website.

## Files
- `index.html` — the site
- `404.html` — shown when a page is not found
- `robots.txt`, `sitemap.xml` — for search engines
- `assets/` — team portraits, icon and `share.png` (the picture shown when the link is shared)
- `tweaks-panel.jsx` — old design panel, no longer used by the site

## Deploying
Auto-deploys to Netlify on every push to `main`. No build step — Netlify just serves `index.html` directly.

## Contact form
Submissions are routed through [Formspree](https://formspree.io) (`mqenperw`) and forwarded to joe@oblongata.co.

## Updating
Edit files locally → commit → push. Netlify rebuilds within ~30 seconds.
