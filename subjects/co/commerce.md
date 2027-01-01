# commerce

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vercel/commerce, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/commerce

## Pinned environment

- Project commit: `3761e52e60df9c6a316e067dbfd7032e494d3634`
- Test commit: `3761e52e60df9c6a316e067dbfd7032e494d3634`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 6.8 to 15.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1 | 8.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/5abb2251-6525-405c-aa88-014fb867165a) |
| 2 | pass with mocks | 92 | 15 | 15.3 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/5e3faab5-ec90-4d70-a979-644e57af3585) |
| 3 | pass with mocks | 92 | 6 | 6.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/a538b3d3-681e-49eb-a6f8-95c97f71b605) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `System Node.js 18.19.1 is too old for Next.js 15.6 (requires >=20.9.0)`
- 1 min: `pnpm install blocked build scripts (sharp)`
- 5 min: `Shopify GraphQL API requires real credentials; build fails with UNAUTHORIZED`
- 2 min: `Mock server query matching incorrectly handled getProducts vs getProduct and getPages vs getPage`

Attempt 2:

- 1 min: `pnpm not available in PATH`
- 1 min: `Node.js 18 too old for Next.js 15 (requires >=20.9)`
- 1 min: `Prettier style violations in components/cart/actions.ts and lib/shopify/index.ts`
- 2 min: `getProducts(), getPages(), getCollection() crash with 500 when Shopify not configured, unlike their guarded siblings`
- 1 min: `[page]/opengraph-image.tsx crashes 500: page.seo accessed on null page because Next 15 params Promise not awaited`
- 1 min: `[search/collection]/opengraph-image.tsx same pattern`

Attempt 3:

- 2 min: `Node.js v18.19.1 incompatible with next@15.6.0-canary.60 (requires >=20.9.0)`
- 0.5 min: `pnpm not installed in container (npm install -g pnpm blocked by no-root policy)`
- 0.5 min: `pnpm refused install due to sharp build scripts (ERR_PNPM_IGNORED_BUILDS)`
- 2 min: `Shopify GraphQL API calls failed during build (no credentials, ECONNREFUSED)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
