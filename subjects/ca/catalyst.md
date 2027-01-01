# catalyst

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/bigcommerce/catalyst, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/catalyst

## Pinned environment

- Project commit: `b341810c43504b5c814be61223c299838d1c1b57`
- Test commit: `b341810c43504b5c814be61223c299838d1c1b57`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 5.3 to 15.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1 | 15.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/acfe95d7-3d6f-4e6f-9d33-1bc82d0b904f) |
| 2 | pass with mocks | 92 | 0.8 | 5.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/92e3e3d0-b222-4294-8be9-1ee71d500009) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18 detected, project requires >=24`
- `pnpm not available`
- 3 min: `generate.cjs required BigCommerce store hash and token`
- 2 min: `next.config.ts crashed when GraphQL fetch failed during build`
- 2 min: `Prerendering routes (favicon.ico, sitemap.xml, robots.txt) crashed on API fetch`

Attempt 2:

- 3 min: `System Node.js is v18.19.1 but project requires >=24.0.0`
- 1 min: `pnpm not found (system had no Corepack or pnpm installed)`
- 8 min: `gql.tada generate-schema requires a live BigCommerce GraphQL endpoint`
- `next.config.ts requires a live BigCommerce GraphQL API to fetch site settings at config time`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
