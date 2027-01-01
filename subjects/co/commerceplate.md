# commerceplate

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zeon-studio/commerceplate, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/commerceplate

## Pinned environment

- Project commit: `7bb3b9ab3b2060eaf74299d4af3bdaa12f6e1e06`
- Test commit: `7bb3b9ab3b2060eaf74299d4af3bdaa12f6e1e06`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 9.9 to 10.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5 | 9.9 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a3b16407-0181-49a4-be7e-11b1ed71e1f1) |
| 2 | pass with mocks | 92 | 2 | 10.2 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0fa29718-56d5-4df9-85df-340787fb92a5) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18 was too old (requires >=22.20)`
- 0.5 min: `yarn not found on PATH`
- 1.5 min: `Shopify client forced https:// prefix, blocking http:// localhost mock`

Attempt 2:

- 1 min: `Node.js v18 was installed but project requires >=22.20.0`
- 2 min: `Shopify store domain placeholder caused 'Invalid URL' errors in Shopify API calls`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
