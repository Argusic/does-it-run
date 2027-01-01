# dsh-modelgo-provider

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/modelgo/dsh-modelgo-provider, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/dsh-modelgo-provider

## Pinned environment

- Project commit: `d407626dfeaab64c592c78667b0f0772f39968e9`
- Test commit: `d407626dfeaab64c592c78667b0f0772f39968e9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 3.7 to 5.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 3.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/45050642-78cf-4ebf-907c-740841f6b8ef) |
| 2 | pass with mocks | 92 | 2 | 5.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/697235e6-ba48-4544-8a1e-98c302ae276f) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 below minimum requirement >=22.19.0`
- 0.5 min: `pnpm not found on PATH (required by DSH plugin installer)`
- 0.5 min: `dsh binary not on PATH for smoke:e2e test`

Attempt 2:

- 1 min: `Node.js v18.19.1 is below the required >=22.19.0`
- 1 min: `pnpm not found on PATH (required by dsh plugin manager)`
- 1 min: `dsh@0.2.2-rc.1 requires Node >=24.9.0 which we don't have`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
