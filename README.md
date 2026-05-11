# hairbyedina.com

Single-page luxury site for Edina — a one-chair hair studio in Urbandale, Iowa.

## Stack
- Plain HTML/CSS/JS, single `index.html`
- Hosted on GitHub Pages
- DNS / SSL / CDN via Cloudflare
- Business email: `hello@hairbyedina.com` via Cloudflare Email Routing (Aden to configure)
- Google Maps: embedded by lat/long, no API key required
- No Formspree — booking is call/text only via `tel:+15155563080`
- No Instagram

## Brand
- **Aesthetic:** Soft & modern. Bone background, sage accent, charcoal type.
- **Type:** Cormorant Garamond (editorial italic serif) + Inter (modern sans).
- **Logo:** Edina's existing two-profile + center scissors mark. Original asset is `assets/Edina logo.svg` (2MB — wraps a 2000×2000 embedded raster). The site uses optimized PNG versions extracted from it: `logo-256.png` (32KB), `logo-512.png` (71KB), `logo-1024.png` (155KB), and `favicon-64.png`. White background was thresholded out so the mark sits on the bone background with no white box around it. If Edina ever has a designer make a clean vector SVG of this logo, drop it into `assets/` and we'll swap.

## Section order
1. Hero (type-only)
2. Gallery — 6 photos
3. Menu — services & pricing
4. About — just the quote
5. Visit — address, hours, map
6. Closing CTA
7. Footer

## Contact + visit info baked in
- Phone: (515) 556-3080 (call / text only — no online booking)
- Email: hello@hairbyedina.com (set up via Cloudflare Email Routing)
- Address: Deer Creek Suites, Urbandale, Iowa
  - Map embed centered on 41.6171111, -93.7895651 (Edina's Studio on Google Maps)
  - Note: exact suite # is intentionally not on the public site — booked clients get it
- Hours:
  - Mon, Wed, Thu, Fri — By appointment
  - Tue, Sat, Sun — Closed

## File map
```
hairbyedina.com/
├── index.html                  Main page
├── CNAME                       hairbyedina.com (GitHub Pages picks this up)
├── sitemap.xml                 For search engines
├── robots.txt                  Allow all
├── README.md                   This file
└── assets/
    ├── logo-256.png            Used in nav and footer
    ├── logo-512.png            Used in closing CTA + retina nav
    ├── logo-1024.png           For high-DPI / future use
    ├── favicon-64.png          Browser tab icon
    ├── Edina logo.svg          Edina's original 2MB master (kept for reference)
    ├── IMG_*.jpeg              Edina's 6 original phone photos (kept for reference)
    └── photos/
        ├── work-01.jpg         1200×1600, ~200KB each
        ├── work-02.jpg
        ├── work-03.jpg
        ├── work-04.jpg
        ├── work-05.jpg
        └── work-06.jpg
```

## To-do before launch
- [ ] Set up `hello@hairbyedina.com` via Cloudflare Email Routing
- [x] Google Analytics 4 wired (`G-34TW3LRWJ2`)
- [ ] Set up Google Search Console; uncomment the verification meta tag in `<head>`
- [x] OG image set to `work-01.jpg` (the blonde lob — strong portfolio piece). Replace with a dedicated 1200×630 crop later if desired.
- [ ] (Optional) Reorder the gallery — `work-01` through `work-06` are placed in numeric filename order; rename the files to reorder

## Deployment

1. Create GitHub repo `hairbyedina.com` (public, or private with Pro for Pages)
2. Push these files to `main`
3. Repo → Settings → Pages → Source: `Deploy from a branch`, branch `main` / `(root)`
4. GitHub picks up the `CNAME` file automatically
5. In Cloudflare DNS for hairbyedina.com:
   - `A` records to GitHub Pages IPs (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) for the apex
   - `CNAME` `www` → `<github-account>.github.io`
   - Proxy status: DNS only (grey cloud) while propagating, then turn proxied (orange cloud) for SSL + perf
6. Wait for HTTPS to provision in GitHub Pages settings (5–30 min)
7. Set up Email Routing in Cloudflare for `hello@hairbyedina.com`

See `BOSATEK-SERVICES-REFERENCE.md` in the parent folder for the full checklist.

## Notes on assets
- The 6 phone photos were optimized from ~12MB total down to ~1.3MB total: resized to 1200×1600 (or equivalent for landscape), JPEG quality 82, EXIF orientation applied then stripped. The originals (`IMG_*.jpeg`) are kept in `assets/` in case Edina wants higher-res versions for print or social.
- The logo SVG Aden uploaded was a 2MB file wrapping a 2000×2000 raster image. We extracted the raster, made the white background transparent, recolored to the site's ink tone, cropped to content, and saved as 256/512/1024px PNGs. The site never loads the 2MB SVG.
