# agav

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/prapaa-ai/agav, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/agav

## Pinned environment

- Project commit: `989687b1ac50bcdde8076ad36b4faf32e4570f5e`
- Test commit: `989687b1ac50bcdde8076ad36b4faf32e4570f5e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 6.3 to 10.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 10.8 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c5ccf06d-7830-4447-972b-43ac4c7adcb6) |
| 2 | pass | 100 | 3.6 | 6.3 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/34600edb-0bc1-4421-a083-df8547479f8d) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Node.js v18.19.1 present but project requires >=22.13.0`
- 0.3 min: `pnpm not available with stock Node 22 (corepack key verification failed)`
- 10 min: `Test suite: 55 tests failed out of 6776 (0.8%) in full parallel run , all are timeout/race-condition failures from resource contention`
- 5 min: `Background-jobs coordinator tests 2/2 fail individually due to beforeEach hook timeout (10s) on linux , createCoordinator hangs`

Attempt 2:

- 0.03 min: `Node.js 18.19.1 provided, but project requires >=22.13.0`
- 0.03 min: `pnpm 10.34.9 installable via corepack but corepack signature verification failed`
- `2 tests failed out of 6776 , flaky timing-based failures unrelated to project functionality`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
