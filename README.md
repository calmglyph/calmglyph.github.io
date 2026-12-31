# calmglyph.com — signature brand home

**STATUS: LIVE at `http://calmglyph.com/` (GitHub Pages: `calmglyph/calmglyph.github.io`, deployed 2026-12-31). HTTPS certificate is still being provisioned by GitHub Pages — check `https://calmglyph.com/` and enable Enforce HTTPS once ready.** Single self-contained `index.html` + `CNAME`.

> The site was migrated off the GoDaddy Website Builder placeholder; GoDaddy DNS now points `A @` at GitHub Pages and `CNAME www` to `calmglyph.github.io`. Zoho mail records were preserved. See `../LAUNCH-CHECKLIST.md`.

## What this is

The premium public home for CalmGlyph, in the signature system (Nocturne dark hero -> Editorial Bone body). Its one job under the moat-first strategy: **capture the owned audience** (email — "The CalmGlyph Letter") so reels/carousels across `@calmglyph` funnel somewhere you control instead of renting the audience from social platforms.

Distinct from `../03-landing/` — that's the *parked* acupressure-mat demand test. Leave it alone.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site — inline CSS + small JS, no build step |
| `CNAME` | `calmglyph.com` (for GitHub Pages / static hosts) |
| `favicon.svg` | Brand favicon (forest + brass) |
| `robots.txt` | Allow all crawlers + sitemap link |
| `sitemap.xml` | Single-page sitemap for `calmglyph.com` |
| `og-image.png` | 1200x630 social share card |

## Typography note (keep this consistent)

Web fonts stand in for the render-pipeline's system fonts, same high-contrast Didone look:
- Headlines: **Bodoni Moda** (web) ≈ `Modern No. 20` (offline PNG/reel renders)
- Body/italic: **EB Garamond** (web) ≈ `Baskerville Old Face` (renders)

If you change one, change the other so the site and the generated graphics stay visually one brand.

## Email form — wire the backend before launch

The signup validates, confirms in-UI, and stores a local `localStorage` backup (`calmglyph_letter_subscribers`) for local testing, but does not yet post to an external mailing list.

To go live, open `index.html` and set the `FORM_ENDPOINT` constant in the script block:

```js
var FORM_ENDPOINT = 'https://formspree.io/f/XXXX'; // or ConvertKit / Beehiiv endpoint
```

When `FORM_ENDPOINT` is set, the form POSTs `FormData` with `email` + `format: 'json'` (Formspree-compatible) and only shows the success message on a successful response. Then test a real submission end to end and delete the local-only fallback if you don't want local copies kept.

## Deploying (static, zero build)

`CNAME` is already set to `calmglyph.com`. Options:

- **GitHub Pages** — push the contents of `02-website/` to a repo, enable Pages, set custom domain `calmglyph.com`, and point DNS (`A` records to GitHub Pages IPs or `CNAME` to `<user>.github.io`).
- **Cloudflare Pages / Netlify / Vercel** — connect repo or upload the folder, attach custom domain `calmglyph.com`, follow their DNS instructions.
- **GoDaddy** — either replace the Website Builder site with a static host via DNS, or use GoDaddy's hosting for a static upload if available.

**Run the `ship-check` gate before publishing** (per global rules — anything customer-facing).

## Verified

Rendered at 1280x900 and 390x844 via headless Chromium against a local server — Bodoni Moda/EB Garamond load, hero + manifesto + triptych + letter + footer all render, layout is responsive (triptych collapses to one column under 720px). Form validation + confirmation path works client-side.
