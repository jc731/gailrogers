# Performance & Build Baseline

**Date:** 2026-10-29  
**Commit:** `06f0c7d` (before the phone-number change)  
**Machine:** local Linux dev box, Node 22.23.2, pnpm 10.32.1, Astro 7.2.0  
**Purpose:** a local reference point. Compare future runs against these numbers, on
the same machine, using the commands at the bottom.

## Build

| Metric | Value |
|---|---|
| `pnpm install --frozen-lockfile` | clean, 2.6 s |
| `pnpm build` wall time (3 clean runs, `dist/` removed each time) | 3.93 s / 3.77 s / 3.70 s |
| Astro-reported page generation | 16 pages in 2.04 s |
| Build warnings / errors | 0 / 0 |
| `astro check` | 0 errors, 0 warnings, 148 hints (8.6 s) |
| `dist/` total | 892 KiB, 16 HTML pages |

The 148 hints are 147 × `ts(6385)` (deprecated API usage) and 1 × `ts(6133)` (unused
declaration). Hints, not warnings — recorded here so a change in the count is visible.

## Shipped assets

| File | Raw | gzip -9 |
|---|---|---|
| `ClientRouter…js` (only JS on the site) | 16,075 B | 5,570 B |
| `Button…css` | 31,879 B | 6,245 B |
| `SectionRenderer…css` | 12,379 B | 1,646 B |
| `index.html` | 36,882 B | 9,716 B |

## Lighthouse 12.8.2 (headless Chromium 154, against `pnpm preview`)

Scores are Performance / Accessibility / Best Practices / SEO. Single run per cell, so
expect a few points of noise on Performance — treat a drop of 5+ as worth a look.

| Page | Form factor | Scores | FCP | LCP | TBT | CLS | Transfer |
|---|---|---|---|---|---|---|---|
| `/` | mobile | 97 / 100 / 100 / 100 | 1.4 s | **2.4 s** | 0 ms | 0.001 | 303 KiB |
| `/` | desktop | 100 / 100 / 100 / 100 | 0.4 s | 0.7 s | 0 ms | 0.001 | 303 KiB |
| `/contact/` | mobile | 100 / 100 / 100 / 100 | 1.4 s | 1.4 s | 0 ms | 0.001 | 594 KiB |
| `/contact/` | desktop | 100 / 100 / 100 / 100 | 0.4 s | 0.8 s | 0 ms | 0.001 | 614 KiB |
| `/practice/divorce/` | mobile | 100 / 100 / 100 / 100 | 1.4 s | 1.4 s | 0 ms | 0.001 | 133 KiB |
| `/practice/divorce/` | desktop | 100 / 100 / 100 / 100 | 0.4 s | 0.4 s | 0 ms | 0.001 | 133 KiB |
| `/map-and-directions/` | mobile | 100 / 100 / 100 / 100 | 1.4 s | 1.4 s | 0 ms | 0.001 | 589 KiB |
| `/map-and-directions/` | desktop | 100 / 100 / 100 / 100 | 0.4 s | 0.8 s | 0 ms | 0.001 | 576 KiB |

Notes:

- The one sub-100 score is home on mobile. Its LCP element is the hero `<section>`
  whose background is `/images/home-banner-slide-1.webp` set via inline
  `background-image`, so the browser cannot discover it until CSS/layout. Recorded,
  not acted on — 2.4 s is still inside the "good" LCP threshold (2.5 s).
- `/contact/` and `/map-and-directions/` transfer ~2× the other pages, presumably
  the embedded map; not investigated.

## Re-running

```bash
pnpm install --frozen-lockfile
rm -rf dist && time pnpm build
pnpm exec astro check

pnpm preview --port 4399            # daemonizes; stop with: pnpm exec astro preview stop
CHROME_PATH=/usr/bin/chromium pnpm dlx lighthouse@12.8.2 http://localhost:4399/ \
  --chrome-flags="--headless=new --no-sandbox" --output=json --output-path=./lh-home-mobile.json
# add --preset=desktop for the desktop column
```
