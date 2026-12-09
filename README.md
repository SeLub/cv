# cv — Serge Lubimoff CV site

Static one-page CV: https://selub.github.io/cv/ (GitHub Pages) — migrating to
[lubimoff.com](https://lubimoff.com) (Cloudflare Pages), see [DEPLOY-DOMAIN.md](DEPLOY-DOMAIN.md).

- `index.html` — main page (branch `lubimov` is what GitHub Pages / CF Pages serve)
- `cv-compact.html` — compact print-friendly version
- `Serge-Lubimoff-CV.pdf` — downloadable CV, re-rendered from `cv-compact.html` (Playwright/Chromium print-to-PDF, 2026-12-09; originally authored from the Profile Summary)
- `_redirects` — Cloudflare Pages rewrites: site answers on `/` and `/cv/`
- Content source of truth: *Serge Lubimoff — Profile Summary* (final revision, 2026-11-11)
