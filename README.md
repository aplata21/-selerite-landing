# Selerite LLC — Landing Page

Intelligent infrastructure. Real growth. The operating system behind the world's most ambitious companies.

Single-file production landing page for **Selerite LLC**, built with Tailwind CSS, vanilla JavaScript, and Three.js.

## What's inside

- `index.html` — the complete landing page (1900+ lines, ~120KB). HTML + CSS + JS in a single file, ready to deploy anywhere.
- `logo-s.png` — Selerite "S" mark used across the site (transparent background, HD).
- `Selerite corporate image.png` — full brand sheet (source of truth for the visual identity).
- `linkedin-logo.png` — 400×400 px square logo for LinkedIn company page.
- `linkedin-banner.png` — 1128×191 px cover image for LinkedIn (exact official spec).
- `linkedin-banner@2x.png` — 2256×382 px high-density version (Twitter headers, future-proofing).

## Sections

The page covers 10 main sections, all with smooth-scroll anchor navigation:

1. **Hero** — Three.js 3D anatomical brain on a chip with the Selerite "S"
2. **Services** — 5 service pillars (AI, Software, Talent, Training, Workforce)
3. **Process** — 4-step methodology (Discover, Design, Deploy, Compound)
4. **Ecosystem + Vision** — 8 value pillars + cosmic spiral-galaxy constellation (canvas)
5. **Benefits** — Bento grid with 6 cards
6. **Case studies** — 3 anonymized verticals (Fintech, SaaS, Industrial)
7. **Company** — About / Careers / Press / Partners / Values
8. **Resources** — Insights / Documentation / Newsletter
9. **Trust center** — SOC2, ISO 27001, GDPR, LGPD, HIPAA + legal subsections
10. **Contact** — Email capture form

## Running locally

The page is a pure static file with **zero build step**. To preview it:

**Option 1 — Just open it**
```
Double-click index.html → it opens in your browser.
```

**Option 2 — Local server (recommended, avoids any CORS quirks)**
```bash
# From the project folder:
python3 -m http.server 8000
# Then visit http://localhost:8000
```

## Deploying

This page is **100% static** — drop it on any host:

- **GitHub Pages** — push to the `main` branch, enable Pages in repo Settings → Pages → Source: `main` / root
- **Netlify / Vercel** — drag-and-drop the folder; auto-deploys on push
- **Cloudflare Pages** — connect this repo, build command: empty, output dir: `/`
- **Any static host** — upload via FTP, S3, etc.

## Tech notes

- **Tailwind CSS** loaded via CDN (JIT) with a custom theme extension for brand colors
- **Three.js r128** powers the hero brain (procedural anatomical generation, sprite stars, custom S sprite on a chip)
- **Canvas 2D** powers the ecosystem spiral-galaxy constellation
- **IntersectionObserver** drives reveal animations with `--d` staggered delays
- Fully **WCAG-friendly**: focus-visible rings, aria-labels, semantic landmarks, reduced-motion respect
- **107 `data-testid`** attributes for Playwright E2E testing

## Brand colors

| Token       | Hex        | Use                  |
|-------------|------------|----------------------|
| `navy`      | `#0B0F17`  | Page background      |
| `slate2`    | `#121826`  | Section alt bg       |
| `electric`  | `#2563FF`  | Primary CTA          |
| `violet2`   | `#7C3AED`  | Secondary accent     |
| `cyan2`     | `#00D2FF`  | Accent / links       |
| `green2`    | `#22C55E`  | Positive metrics     |
| `amber2`    | `#F59E0B`  | Warm accent          |
| `ink`       | `#FFFFFE`  | Headings             |
| `gray2`     | `#E6E8EE`  | Body text            |

## License

© 2026 Selerite LLC. All rights reserved.
