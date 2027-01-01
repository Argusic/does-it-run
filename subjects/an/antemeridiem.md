# antemeridiem

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mark-when/antemeridiem, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/antemeridiem

## Pinned environment

- Project commit: `8082a7d079e0fcff1a4afca421ee3ecca7faa32d`
- Test commit: `8082a7d079e0fcff1a4afca421ee3ecca7faa32d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 9.8 to 16.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 18 | 16.7 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2c4d4d02-e747-4cb5-87d5-4582d865f3c4) |
| 2 | pass | 100 | 2.5 | 9.9 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bd7df18e-682e-44e5-9b94-62fc888f87d4) |
| 3 | pass | 100 | 10 | 9.8 | 0 | 0 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/7fee6ba3-4864-4f64-96e9-043972f981f8) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js version mismatch: .nvmrc requires 24, container has 18`
- 5 min: `Playwright Chromium sandbox: --no-sandbox required in this container`
- 5 min: `23 parallel Playwright workers caused 100% test timeout failure`

Attempt 2:

- 2 min: `System Node.js is v18.19.1 but project requires Node 24 LTS`
- `8/23 Playwright tests failed with 23 parallel workers due to CPU/memory contention in constrained container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
