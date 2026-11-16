# ORM Calc — Fully Corrected Site Package

Every page of onerepmaxcalculator.me rebuilt from the live site with all audit fixes applied and
machine-verified: **mojibake 0, all head tags complete, all links/images resolve, schemas valid,
tables/iframes/headings a11y-correct.** The 35 standalone "tool pages" are **removed** — they were
full duplicate copies of the homepage app (GSC's "Crawled - currently not indexed" bucket),
including the 4 "retired" calculator URLs that a Nov 10 crawl proved are live duplicates, not
redirected; each URL now 301s to the homepage with that tool's tab pre-opened (`/#tab=…`).
Sitemap is 29 URLs.

## What's in here

```
index.html                 homepage = the whole calculator app (35 tool tabs)
about.html … etc.          static info/legal pages (15), flat .html at root
articles/*.html            all 12 article pages
articles/index.html        articles index
404.html                   custom 404 (noindex, absolute asset paths — now works on nested URLs too)
styles.css / pages.css     stylesheets + skip-link & cta-box h2 rules, #tabs selector fixed
script.js                  unchanged (was already clean)
robots.txt                 unchanged
sitemap.xml                rebuilt: no BOM, 29 URLs (35 duplicate tool pages removed),
                           <lastmod> added
_headers                   Cloudflare Pages header rules (CSP + nosniff)
_redirects                 301s: 8 old article URLs (all forms), /index.html, /articles.html,
                           and the 35 removed tool pages → /#tab=<tool> (see GSC-ACTIONS.md)
images/*.jpg|png|webp      all 21 content images, re-encoded, + WebP twin for each
images/og/*.jpg            12 fresh 1200×630 OG crops (one per article)
og-image.jpg               root OG image (verified already 1200×630)
```

**Not in this package (deliberately):** the 35 SPA tool pages (`/rep-max-calculator`,
   `/rest-timer`, `/plate-game`, `/calculator-reference`, `/1rm-calculator`, `/plate-calculator`,
   `/training-tracker`, `/wilks-dots-calculator`, …) and `generate-sitemap.js`. Delete all of them
   from your Pages project when deploying. The tools all live on in the homepage app; the
   redirects preserve every old URL.

## Deploy order

1. **Delete from your Pages project:** the 35 standalone tool pages (`rep-max-calculator.html`,
   `1rm-calculator.html`, `plate-calculator.html`, `training-tracker.html`,
   `wilks-dots-calculator.html`, `rest-timer.html`, `plate-game.html`, `calculator-reference.html`,
   `calculator-settings.html`, `recovery-score.html`, `lifter-archetype-calculator.html`, … every
   root page that contains `id="panel-"`) and `generate-sitemap.js`. The `_redirects` file below
   keeps every URL working.
2. **Upload `images/` first** (replace the current `/images/`), plus `og-image.jpg` at the root.
   The article `<img>` tags now use the WebP twins via `<picture>` — both formats ship here.
3. Upload **the remaining `.html` files** (homepage, 15 info/legal pages, articles/, 404).
   Also **delete any leftover old article files** (`01-…`–`08-…`) from the project if present —
   the `_redirects` file now routes their URLs.
4. Upload `styles.css`, `pages.css`, `script.js`, `robots.txt`, `sitemap.xml`, `_headers`.
5. Upload **`_redirects`** — 301s for the 8 old article URLs (all forms), `/index.html`,
   `/articles.html`, and the 35 removed tool pages → `/#tab=<tool>`. If your project already has
   a `_redirects` file, merge instead of overwrite (see GSC-ACTIONS.md). Dashboard Redirect Rules
   for the tool URLs are NOT working (Nov 10 crawl: all serve 200 duplicates) — keep redirects for
   these paths only in `_redirects`, in the `/#tab=<tool>` format.
6. In Search Console: re-submit `sitemap.xml`, validate the three indexing issues
   (step-by-step in GSC-ACTIONS.md), request indexing for homepage + articles over a few days.

## Every fix applied (matches the audit report)

**Critical**
- Mojibake eliminated sitewide (~2,900 replacements): `©`, `❤️`, `…`, `≈`, `→`, `é` (Pallarés),
  `×`, `÷`, `−` — including inside formulas (`100 × (1 + 5 ÷ 30)`), table headers, calculator UIs,
  headers and footers of all 63 pages.
- sitemap.xml: removed the 4 URLs that 301-redirect, added `<lastmod>`, removed UTF-8 BOM.

**High**
- Meta robots standardized on all 60 indexed pages:
  `index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1`.
- OG/Twitter completed on every page: full block added to affiliate-disclosure, changelog, donate,
  sitemap; missing `og:image:alt` / `og:site_name` / `twitter:image:alt` added everywhere else.
- Articles now use real 1200×630 OG crops (`images/og/<slug>.jpg`) matching the declared dimensions.
- Article JSON-LD: `image` added to all articles (was missing on 4); re-serialized valid JSON.
- Skip-to-content link on every page + `id="main"` on every main element.
- Homepage `<nav role="tablist">` landmark conflict fixed (`nav > div#tabs`), CSS `#tabs` selector updated.
- `<footer>` landmark added on the 31 app pages that had an orphaned `</footer>` closing tag.
- 12 YouTube iframes → `youtube-nocookie.com`, `frameborder` removed, `loading="lazy"`,
  `referrerpolicy`, full `allow` list kept, titles preserved.
- 11 article tables: `<caption>` written from each table's actual content + `scope="col"` on all `th`.
- Heading skips fixed: articles index cards `h3→h2` (11×), DOTS article CTA `h3→h2` (+ CSS rule).
- 32 thin meta descriptions rewritten to 110–165 chars, grounded in each page's real features.
- Internal links de-redirected: `/articles` → `/articles/`, retired calculator URLs → `/#tab=…`.

**Polish**
- Homepage title → "One Rep Max Calculator & 34 More Strength Tools — ORM Calc" (58 chars);
  articles index → "1RM & Powerlifting Guides — ORM Calc"; DOTS article trimmed to ≤60 chars.
- All 21 images re-encoded + **WebP twins**, wrapped in `<picture>`; HTML `width`/`height` now match
  the real file dimensions (they previously declared 2560px for 1200px files).
- `decoding` hints, `_headers` with Content-Security-Policy + nosniff (connect/script allowlists
  include ahrefs analytics only).
- 404 page: stylesheets switched to absolute paths (relative ones broke on nested 404 URLs).
- Missing `</body></html>` closing tags added where the source omitted them (e.g. glossary).

## Decisions made where the original was unrecoverable (review these)

1. **Header logo glyph** (corrupted beyond recovery on ~47 pages) was **removed** — the logo is now
   the clean text "One Rep Max & Strength Calculators". If you remember the original glyph (arrow?),
   re-add it deliberately.
2. **"Reach the Calculators" CTA arrow** restored as `→`.
3. **Custom-percentages input label** on the percentage calculator was unrecoverable; it now reads
   `(comma separated, e.g. 72.5, 87.5)` — matching that input's own placeholder exactly.
4. **Inline anti-devtools scripts** (right-click blocker + console message) were moved from `<head>`
   to the end of `<body>` — identical behavior, no longer parse-blocking. Functionality unchanged.

## Post-deploy verification (2 minutes)

- Open `/rest-timer` → must 301 to the homepage with the Rest Timer tab active. Same spot-check
  `/recovery-score` (Fatigue & Recovery tab) and `/rep-max-calculator` (Rep Max tab).
- If the redirect lands on the homepage but the tool tab is NOT pre-opened, your `_redirects`
  target lost its `#tab=` fragment — switch those rules to Cloudflare dashboard Redirect Rules.
- Open any page, view source → search for `Ã` or `âˆ` → must find nothing.
- Browse 2–3 calculators with the console open: no new JS errors (the tab wiring is unchanged).
- Data-dependent tools (forecast, meet mode, badges, tracker) show empty states until a visitor
  saves a Profile/log entry once — that is by design, not breakage.
- Share one article URL in a chat app → preview should show the new 1200×630 crop.
- Rich Results Test on any article → Article + FAQPage + BreadcrumbList, no errors.
