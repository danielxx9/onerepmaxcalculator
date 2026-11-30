# Google Search Console — Complete Fix (November 26 export)

Source: your four CSVs (Chart, Metadata, Critical issues, Non-critical issues) — data through
2026-11-23. Indexed collapsed 24 → 7, "Not indexed" spiked to 84, impressions hit 0 on Nov 14.

**Root cause found by live probing (Nov 26):** the site that Google is crawling is still the
OLD deploy. Proof:

- `/tools/1rm-calculator`, `/tools`, `/tools/bulk-calculator` → **404 live** (the tools section
  is not deployed at all)
- `/1rm-calculator`, `/bulk-session-calculator`, `/calculator-reference` → still 301 to
  homepage tabs (`/#tab=…`) — the OLD redirect strategy
- Live sitemap = 29 URLs (the old one); this package's sitemap = 57 URLs

Every GSC bucket is downstream of that one fact, plus the redirect chaos of the Nov 6–14 window.

## Issue-by-issue

### 1. "Page with redirect" — 16 pages (Validation: Failed)

Google holds ~16 URLs from the SPA era that now redirect. On the OLD site, 11+ calculator URLs
redirect to `/#tab=…` homepage anchors. Google will never index a hash-target as a new page, so
these sit in this bucket forever — that is why validation Failed.

**Fixed in this package:** those URLs now 301 to real, dedicated, indexable pages
(`/1rm-calculator` → `/tools/1rm-calculator`, 25 rules), so Google transfers the signals into
indexable pages instead of into a tab. Directory roots got explicit 301s too
(`/tools` → `/tools/`, `/articles` → `/articles/`), which are cleaner than the automatic 307s.

### 2. "Redirect error" — 1 page (Not Started)

A single redirect whose target errored during the broken window (a redirect landing on a 404, or
a chain). The package's redirect map was machine-audited: zero chains, zero loops, zero targets
that don't exist as files (`scripts/site_index_audit.py` — red_chain / red_dead / red_shadow all
empty). After deploy, run VALIDATE FIX; it clears.

### 3. "Not found (404)" — 4 pages (Started)

Almost certainly `/tools/*` URLs from the 57-URL sitemap you submitted, hitting the OLD 29-URL
site — everything under `/tools/` 404s today. After deploy all 57 sitemap URLs return 200
(machine-verified: sitemap ↔ files ↔ canonicals 1:1). VALIDATE FIX clears it.

### 4. "Alternative page with proper canonical tag" — 1 page (Started)

A URL that serves 200 while its canonical points elsewhere (trailing-slash variant of a page).
The package now has one canonical form everywhere: `/tools/` (with slash — the form Cloudflare
Pages actually serves for directories), `/articles/` (same), self-referencing canonicals on all
57 indexable pages, `og:url` matching, and `noindex` on 404.html. Nothing dual-canonical remains.

### 5. "Crawled - currently not indexed" — 29 pages (Validation: Failed)

The whole known-URL set crawled through the broken window: Google re-crawled during the
redirect/404 storm, trust collapsed (impressions → 0 on Nov 14), and it declined to index.
Nothing is technically wrong with those pages; the signal environment was. This package gives
Google a materially better site to re-crawl:

- 12 long-form articles upgraded to the premium dark editorial design (faster, cleaner,
  unique metadata — zero duplicate titles/descriptions, machine-verified)
- 28 real tool pages with unique content (replacing SPA-tab dead ends)
- fresh `lastmod` on every touched page (2026-11-26)

### 6. "Video isn't on a watch page" — 3 videos (Video indexing report — informational)

Your articles embed 13 YouTube tutorials across 8 pages. This flag means those videos won't
surface as watch-page video results — it does NOT affect page indexing or ranking.

**Done in this package:** every embedded video now has accurate `VideoObject` JSON-LD
(name from the real iframe title, thumbnail, embedUrl — 13 nodes, all parse-validated). This
lets Google associate correct metadata/thumbnails with the videos.

**Expectation:** the flag itself can persist for embeds (a "watch page" means the video IS the
page's main content) — that is fine and does not need further action. **One TODO for you:** for
full video rich-result eligibility, add `"uploadDate"` to each VideoObject with the real upload
date from your YouTube Studio (I did not invent dates). Find the blocks by searching the 8
article files for `"VideoObject"` and add one field per node, e.g.
`"uploadDate": "2025-03-14T08:00:00+00:00"`.

## Deploy + validation playbook (in order)

1. **Deploy the whole package** (it is atomic — every file is consistent with every other).
2. **Verify live (2 minutes):** all of these must return 200:
   `https://onerepmaxcalculator.me/tools/1rm-calculator`, `/tools/`, `/articles/what-is-1rm`,
   `/sitemap.xml` (57 URLs), and `/1rm-calculator` must now 301 to
   `/tools/1rm-calculator` (no longer `/#tab=1rm`).
3. **GSC → Sitemaps:** re-submit `sitemap.xml`.
4. **URL Inspection → Request indexing** for: homepage, `/tools/`, 3–4 top articles, 3–4 top
   tools. Spread over several days (Google soft-limits these).
5. **VALIDATE FIX** on all five critical issues (Pages report) and the video report.
6. **Timeline:** redirects re-classify in 1–2 weeks; 404s clear in days after deploy;
   re-indexing of articles in 1–3 weeks; tool pages follow. Watch `Indexed` climb toward ~55+
   and impressions recover. If something is still stuck after a month *while impressions grow*,
   re-audit that page then — not before.

## One thing to double-check in your Pages project

If the project already has a `_redirects` file or dashboard Redirect Rules from the earlier
strategy (tool URLs → `/#tab=…`), **delete/replace them** — the package's `_redirects` is the
single source of truth now. Old tab-target rules would fight the new tool-page redirects and
recreate the "Page with redirect" bucket.
