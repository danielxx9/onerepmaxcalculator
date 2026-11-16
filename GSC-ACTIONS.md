# Google Search Console — Every Reported Issue, Cause, and Fix

Source: your uploaded GSC export (week to 2026-11-06). Known pages ≈ 57, Indexed 23,
Not indexed 34 — and the buckets below account for all 34 exactly.

## Addendum — your November 15 export (data through Nov 9)

The new export reads: Alternative page with proper canonical tag — **2** pages; Crawled -
currently not indexed — **7** pages; non-critical issues — none. That is the same story
shrinking, not a new problem:

- **The 2 "alternative pages"** are old numbered article URLs Google happened to crawl before
  the Nov 6 slug swap (4 → 2 as it processes them). Sections 1–2 above cover them: after you
  deploy this package, every old URL form 301s to its new slug — click VALIDATE FIX and they
  drain.
- **The 7 "crawled, not indexed"** are the same population as section 4: Google has now crawled
  7 of the 35 homepage duplicates (or young utility pages) and declined them. Deploying the
  package removes all 35 duplicates and consolidates them into the homepage; this bucket drains
  as that propagates. Nothing new to fix.
- "Not found (404)" and "Page with redirect" simply didn't make this export's top rows — buckets
  in motion. Sections 2–3 still stand.

### "Video isn't on a watch page" — 3 videos (separate Video indexing report)

This is **not a page-indexing problem**. Your articles embed YouTube tutorials via iframes
(12 embeds across 8 articles); Google auto-detects embedded videos and lists them in the Video
indexing report, flagging pages where the video is not the page's main content. Effect: those
videos won't surface as video-mode search results. Your pages' indexing and ranking are
completely unaffected.

**Action: none.** Keep the embeds — they add genuine value to the articles. The only way to
clear the flag is a dedicated watch page per video (video as the page's main content), which is
not worth building for tutorial embeds. Do NOT add VideoObject schema to the articles to make
the flag go away: marking a video as the main content of an article it merely illustrates is
misleading structured data and risks a manual action.

## 1. "Alternative page with proper canonical tag" — 4 pages (Not Started)

**Cause:** Your launch set of articles lived at numbered URLs (`/01-what-is-a-one-rep-max-1rm`, …
`/08-…`). On Nov 6 you replaced them with clean slugs (`/articles/what-is-1rm`, …). Each old page
declared `rel=canonical` pointing at the new slug, so Google agreed and classified the old URL as an
"alternative page" — for the 4 old URLs it happened to crawl while they were still live.

**Fix applied:** 301 redirects in the new `_redirects` file, for every old URL form
(root and `/articles/`, with and without `.html`). A 301 is strictly better than a
canonical-only duplicate: all signals flow to the new URL and the report empties out.

**After deploy:** GSC → Indexing → Pages → click the issue → VALIDATE FIX. Google re-crawls and
moves these to "Page with redirect" and then out of the report. Expect 1–3 weeks for full clearance.

## 2. "Not found (404)" — 4 pages (Started)

**Cause:** Same 8 old article URLs — the 4 that were first crawled *after* the Nov 6 swap hit a 404.
I probed all forms live (`/01-…`, `/articles/01-…`, with/without `.html`): all 404 today.

**Fix applied:** Same `_redirects` rules cover these — after deploy every old URL returns a 301 to
the correct new article, and validation passes.

## 3. "Page with redirect" — 17 pages (Started)

**Cause:** This bucket is informational, not an error. It contains:
- the 4 retired calculator URLs (`/1rm-calculator` → `/#tab=1rm`, etc.) — your dashboard 301s for
  these are **not active**: the Nov 10 crawl caught all four serving live 200 duplicates, so the
  package's `_redirects` now covers them too;
- Pages' automatic redirects Google crawled: trailing-slash variants (`/articles/what-is-1rm/` →
  `/articles/what-is-1rm`), `/index.html` → `/`, `/articles.html` → `/articles/` (307s);
- plus any `http://` / `www.` variants it tried.

**Action:** No site change needed — targets are correct. After deploy, VALIDATE FIX on this issue;
Google re-crawls each redirecting URL, confirms the target returns 200, and marks the issue
"OK". Nothing else to do.

## 4. "Crawled - currently not indexed" — 9 pages (Started)

**Cause (updated after the tool-page audit):** I loaded and drove every one of the 35 standalone
"tool pages" in a headless browser — they are not standalone tools at all: each one is a **full
copy of the homepage app** (all 35 calculator panels, ~76 KB, generic H1) with only the
`<title>`/meta and ~1.5 KB of SEO text unique. Google sees 35 near-duplicates of `index.html` and
rightly declines to index most of them — this bucket is almost certainly those duplicates, plus
the usual young-site deferral of utility pages. A fresh crawl of the live site on Nov 10
confirmed all 35 are still live 200 pages and all 35 are listed in the live sitemap (64 URLs).

**Fix applied (this package):** all 35 duplicate pages are **removed** and each URL now 301s to
the homepage with its tool pre-opened (`/rest-timer` → `/#tab=timer`, `/1rm-calculator` →
`/#tab=1rm`, `/wilks-dots-calculator` → `/#tab=score`, … 35 rules in `_redirects`). Nothing is
lost for users: every tool still lives in the homepage app (all 35 tabs verified working on
desktop and mobile), and the app parses the URL hash on load (`hash.tab`), so each redirect lands
directly on the named tool. Consolidating 35 duplicate URLs into one canonical page is a
meaningfully better indexing signal than any metadata tweak.

**Why 35 and not 31, and the fragment-format bug:** the four "retired" calculator URLs
(`/1rm-calculator`, `/plate-calculator`, `/training-tracker`, `/wilks-dots-calculator`) had been
assumed to be handled by existing dashboard redirects — the Nov 10 crawl proved they are live 200
full-app duplicates, so the package now removes and redirects them too (`1rm`, `plate`,
`tracker`, `score` tabs complete the 1:1 page↔tab mapping). Separately, the earlier pass had
written the tool-page targets as bare fragments (`/#timer`) — the app reads the hash as
URLSearchParams and only honors `#tab=…`, so a bare fragment would land on the default tab with
the tool NOT pre-opened. All 35 rules now use the correct `/#tab=<tool-id>` format, verified
against the tab ids in `index.html`.

**About the tools "some working, some not":** all 35 tabs and their calculators were driven in a
real browser — 0 JavaScript errors, every panel renders output. ~10 tools (progress forecast,
meet-day mode, milestone badges, imbalance detector, tracker, log, goal, recovery, profile,
data-export) read your **saved profile/log data from localStorage** — in a fresh browser (or
incognito, or another device) they show empty/zero states and look broken, while self-contained
calculators (1RM, percentage, warm-up, converter) work instantly. That's the behavior you saw;
nothing is actually dead. On the site, the Settings tab saves defaults into that same storage, so
once a visitor fills the Profile/Tracker once, all the data-dependent tools light up.

**Also removed:** `generate-sitemap.js` (the "auto sitemap updater" you added to the project root)
— delete it from your Pages project. It is a Node build script (`fs.readdirSync` /
`writeFileSync`); it cannot run in a browser and nothing links to it, so it never updates anything
— it just sits at a public URL. If you ever ran it locally, its output was the old sitemap
*without* `<lastmod>` (which the audit found). The static `sitemap.xml` in this package is the
source of truth now.

**Playbook (in order):**
1. Deploy the package (especially `_redirects`, the rewritten pages, and the new sitemap).
2. In GSC: Indexing → Sitemaps → re-submit `sitemap.xml` (the new one with `lastmod`).
3. URL Inspection → Request indexing for the homepage and all 12 articles (do them over a few days,
   not all at once — Google soft-limits these requests).
4. Validate the three issues above, then wait 2–4 weeks and re-check Pages.
5. Expect the articles to index first; the 9 utility pages follow. If a page is still
   "Crawled - currently not indexed" after a month *with impressions growing*, re-audit it then —
   not before.

## 5. Chart — impressions 11→22/day, indexed 23/57

Consistent with a two-week-old site mid-index-wave. Nothing here contradicts the fixes; the number
to watch is **Indexed** climbing toward ~55 over 3–6 weeks while the four buckets above drain.

## One thing to double-check in your Pages project

If your project already contains a `_redirects` file, **merge** the rules from this package's
`_redirects` into it instead of overwriting. Do NOT rely on dashboard Redirect Rules for the
calculator URLs: the Nov 10 crawl proved any that exist are not firing (all 35 tool URLs serve
live 200 duplicates). One format rule — redirect targets must be `/#tab=<tool-id>` (the app parses
the hash as URLSearchParams and reads the `tab` key); a bare `/#<tool-id>` will NOT pre-open the
tool.
