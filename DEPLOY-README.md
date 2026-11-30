# DEPLOY README — ORM Calc with 27 standalone tool pages

This directory is the COMPLETE, deploy-ready site: your existing site plus 27
standalone tool pages under `/tools/`, a Tools Directory hub, a patched
`script.js` that runs both the homepage app and every standalone page, updated
`sitemap.xml` (57 URLs), updated `_redirects`, repointed article CTAs, and the
homepage "View All 35 Tools" card now linking to `/tools`.

Everything in this package was verified end-to-end before delivery:
- Real browser tests (Chromium): 14 tool pages + hub render with **zero console
  errors**; the plate calculator computes live (target 122.5 kg -> per side
  51.25 kg); the 1RM page returns the reference answer (100 kg x 5 -> 116.7 kg);
  the homepage still has all 35 tabs, switches panels and computes identically.
- Static validator: 373 checks passed (canonicals, 3 JSON-LD blocks per page,
  unique word counts 300+, sitemap/redirect consistency, no dangling links).

## How to deploy

1. Replace your repo's working tree with the contents of this directory
   (same file layout as your site: index.html, script.js, styles.css,
   pages.css, _headers, _redirects, sitemap.xml, articles/, images/, tools/).
   Do NOT touch _headers beyond what is here - it is unchanged on purpose.
2. Commit as ONE commit (easy rollback):
   git add -A && git commit -m "Standalone tool pages: 27 pages + /tools hub + page-safe script.js"
   git push
3. Wait for the Cloudflare Pages build, then run the checks below.

## Post-deploy checks (5 min)

For each of a few pages:
  curl.exe -s -o NUL -w "%{http_code}`n" https://onerepmaxcalculator.me/tools/plate-calculator
  curl.exe -s https://onerepmaxcalculator.me/tools/plate-calculator | findstr /i canonical
Redirects (single hop):
  curl.exe -sI https://onerepmaxcalculator.me/1rm-calculator | findstr /i "HTTP location"
  -> expect 301 and "location: /tools/1rm-calculator"
Hub: https://onerepmaxcalculator.me/tools -> 200.
Homepage: click through 4-5 tabs, confirm identical behaviour.

## Search Console (day of deploy)

1. Sitemaps -> submit sitemap.xml (now 57 URLs).
2. URL Inspection -> Request indexing for: /tools, /tools/1rm-calculator,
   /tools/plate-calculator, /tools/wilks-dots-calculator.
3. Over the next two weeks request the rest in batches of 2-3.
4. Expect "Crawled - currently not indexed" in weeks 1-4; that is normal.
   "Alternate page with proper canonical" on a new page = content still too
   thin vs. its twins -> deepen that page.

## Design decisions baked in (do not undo casually)

- 27 pages, not 35: 8 tools (Training Progress Tracker, Training Log, Profile,
  Data Export, Milestone Badges, Guess the Plates, Side-by-Side Comparison,
  Calculator Settings) are app features with no search demand. Page-ifying them
  recreates the thin-page duplicate-content failure from Nov 2026. They stay as
  homepage tabs and their legacy URLs still redirect to /#tab=<id>. To add a
  page later: add its copy to scripts/tools_data_b.py and rerun the build.
- OG images: all pages share the site og-image.jpg (no 404 risk). Per-page
  1200x630 images in images/og/<slug>.jpg are a cheap upgrade later.
- script.js is patched in place (7 surgical patches) so ONE file serves the
  homepage app and all standalone pages: null-safe $ and $id helpers, guarded
  tab engine, isolated per-module init, no hash writes from tool pages.
  The homepage behaviour is regression-tested against the original.
- Legacy URLs 301 to /tools/<slug> (single hop). Never 410 or noindex them.

## Rollback

One revert restores the exact pre-split site:
  git revert <deploy-commit-sha> && git push
