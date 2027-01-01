# google-maps-leads-scraper

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/userisaziz/google-maps-leads-scraper, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/google-maps-leads-scraper

## Pinned environment

- Project commit: `75f0a101863e036731a5489f551e751ad04ff35e`
- Test commit: `75f0a101863e036731a5489f551e751ad04ff35e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.5 to 17.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 18 | 17.4 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c42f004a-17e8-4181-ae26-aa4db8f75c32) |
| 2 | pass | 100 | 18 | 6.5 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e750da38-6b59-44a4-af91-23ae62a2d47d) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node.js 18.19.1 vs required 20+ , vitest 4.x, Vite 6, tailwindcss/vite 4.x, patchright 1.x all require Node 20+`
- 2 min: `better-sqlite3 native .node binding reported NODE_MODULE_VERSION 108 but Node 18.19.1 at runtime requires version 109 , prebuild-install downloaded/inbuilt wrong-ABI binary`
- 1 min: `patchright-core/lib/bootstrap.js calls process.exit(1) when Node < 20, crashing vitest suite mid-run`
- 1 min: `undici 7.x uses globalThis.File which is undefined in Node 18`
- 2 min: `Rust crate btls-sys requires libclang for bindgen , not installed and no root to install it`
- 3 min: `npm run build (Vite renderer build) fails: @tailwindcss/vite is ESM-only and can't be loaded by Vite 5's CJS config bundler on Node 18`

Attempt 2:

- 2 min: `Node.js 18.19.1 too old (needs 20+) , eslint, vitest, tailwindcss, better-sqlite3 all rejected it`
- 1 min: `better-sqlite3 native module compiled for Node ABI 127 but Electron needs ABI 130`
- 1 min: `No browser installed for scraping (patchright missing chromium)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
