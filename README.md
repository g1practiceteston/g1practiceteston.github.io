# Site #1b — GitHub USER Site (Cloud Stacking series)

GitHub USER site version of Site #1: the same proper 7-page static
website, a free study companion to https://g1practiceteston.ca/ — NOT a
single-page site. Repo name must be exactly `g1practiceteston.github.io`
so the site serves at the root URL https://g1practiceteston.github.io/
— the main page Jessica is submitting to Google Search Console.

## Duplicate-content note (honest)

The same 7-page guide also lives at the project site
https://g1practiceteston.github.io/g1-ontario-study-guide/ (repo
`g1-ontario-study-guide`, Cloud Stacking Site #1). The content on both
URLs is identical. The root URL in this repo is the one Jessica is
submitting to GSC as the main page; the project URL remains live as well.

## Pages

1. `index.html` — Home: Ontario G1 Practice Test Study Guide
2. `ontario-road-signs.html` — Road signs by shape, colour and family
3. `g1-rules.html` — Right of way, speed, sharing the road, demerit points
4. `practice-test.html` — How the practice test works, 304 questions, simulator
5. `g1-test-fees.html` — $159.75 package breakdown, total cost to full G
6. `how-to-take-g1-test.html` — 7-step DriveTest visit, walk-in process
7. `faq.html` — 8 FAQs with FAQPage JSON-LD

Shared: `style.css` (navy #12264A + yellow #FFBD16), same header nav and
footer on every page, internal links between pages in body text.

## Facts used (verified sources only)

- G1 format: 40 questions, 2 sections x 20, 16/20 (80%) in EACH section,
  scored separately (Jessica first-hand: passed first try, 90%, 2024).
- Practice questions: 304 total — Rules 151, Signs 102, Regulatory 49
  + 2 warning-only. NEVER 342.
- Fees: G1 package $159.75 = $16 + $53.75 + $90; rewrite $16;
  G road test $91.25; total first-try $251.
- Sources: cheat-sheet.md, d2-fees-guide.md, d1-process-guide.md,
  ontario-road-signs-hub-draft.md, b2-road-sign-shapes-and-colours.md,
  c1-right-of-way.md, c2-sharing-road.md, c7-demerit-fines.md
  (all under ~/workspace/g1-topical-authority/).

## Deploy (parent / Jessica — NOT done by this build)

1. Create a GitHub repo named exactly `g1practiceteston.github.io`,
   upload all files in this folder to the repo root, enable GitHub
   Pages (Settings > Pages, branch `main`, folder `/ (root)`).
   `.nojekyll` is included so Pages serves the files as-is.
2. Base URL is already the root URL in `sitemap.xml` and `robots.txt`:
   `https://g1practiceteston.github.io/` — no placeholder left to fix.
3. Jessica adds the live root site to Google Search Console and requests
   indexing for all 7 pages.

## Backlink-sheet note

This site is the root/main-page companion to Cloud Stacking Site #1
(GitHub Pages, 7 pages, all linking to g1practiceteston.ca). The
parent records it on the backlink sheet when it goes live.
