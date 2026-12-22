# Performance check: Orkestrate website, 2026-12-22

Scope: cut hosting usage with the same look. Tested on a Netlify draft of the production build, desktop browser, no throttling.

| Measure | Before | After |
|---|---|---|
| Published files | 88 MB | 2.2 MB |
| Background video | 25.8 MB | 67 kB |
| Full home page visit (scrolled to the end) | about 26 MB | 0.34 MB, 33 requests |
| Server functions | 1 (Next.js server) | none, plain files |
| Layout shift on `/` | not measured | 0.03 |
| JavaScript on first load, `/` | about the same | 177 kB |

| # | Item | Result | Evidence |
|---|---|---|---|
| 2 | Static pages | Pass | all routes exported as HTML |
| 3 | Images | Pass | WebP at display size, largest 14 kB |
| 5 | Self-hosted fonts | Known issue | Poppins still comes from Google; kept on purpose, it adds nothing to hosting usage |
| 7 | JavaScript budget | Pass | 177 kB on `/`, 136 kB on `/contact` |
| 25, 27 | CDN and browser cache | Pass | media 30 days, hashed files 1 year |
| 30 | Timers | N/A | the `setInterval` hits drive on-page animations and make no requests |
| 36 | Slow phone test | Not done | LCP and INP were not measured |

Items on databases, server work and AI do not apply: the site has none.
