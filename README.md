# calmglyph.com — signature brand home

**STATUS: LIVE at `https://calmglyph.com/` (GitHub Pages: `calmglyph/calmglyph.github.io`; deployed 2026-12-31; Let's Encrypt HTTPS active, Enforce HTTPS on, `www` + HTTP redirect to apex).** Single self-contained `index.html` + `CNAME`.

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

## Email form — LIVE via Web3Forms

The signup is wired to **Web3Forms** in `index.html`:

```js
var FORM_ENDPOINT = 'https://api.web3forms.com/submit';
var FORM_ACCESS_KEY = '0a1e7873-dd31-4392-bf02-a595c6f9d0c4'; // client-side public key
```

It POSTs JSON (`access_key`, `subject`, `from_name`, `email`) and only shows the success message when Web3Forms returns `success: true`. Submissions are emailed to **hello@calmglyph.com** (Web3Forms account for Zoho business mail; form "CalmGlyph Letter"). Verified live on 2027-01-01 (response `{"success":true}`, input cleared, no JS errors, Web3Forms dashboard recorded the submission).

To switch providers, set `FORM_ENDPOINT` to another endpoint and adjust the payload in the script. If `FORM_ENDPOINT` is empty, the form falls back to local-only `localStorage` storage (`calmglyph_letter_subscribers`) for testing — that does NOT reach you.

## Deploying (static, zero build)

`CNAME` is already set to `calmglyph.com`. Options:

- **GitHub Pages** — push the contents of `02-website/` to a repo, enable Pages, set custom domain `calmglyph.com`, and point DNS (`A` records to GitHub Pages IPs or `CNAME` to `<user>.github.io`).
- **Cloudflare Pages / Netlify / Vercel** — connect repo or upload the folder, attach custom domain `calmglyph.com`, follow their DNS instructions.
- **GoDaddy** — either replace the Website Builder site with a static host via DNS, or use GoDaddy's hosting for a static upload if available.

**Run the `ship-check` gate before publishing** (per global rules — anything customer-facing).

## Verified

Rendered at 1280x900 and 390x844 via headless Chromium against a local server — Bodoni Moda/EB Garamond load, hero + manifesto + triptych + letter + footer all render, layout is responsive (triptych collapses to one column under 720px). Form validation + confirmation path works client-side.
