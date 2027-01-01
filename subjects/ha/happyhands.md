# happyhands

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ShuaiMXu/happyhands, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/happyhands

## Pinned environment

- Project commit: `4010bdb8400b80c91bc82b9b00f5a5c1f7622671`
- Test commit: `4010bdb8400b80c91bc82b9b00f5a5c1f7622671`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.8 to 5.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6.7 | 5.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/42dd9b31-943b-46a2-a34c-a522f997e2b1) |
| 2 | pass | 100 | 6.5 | 2.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/60d52c70-79da-48e4-9d61-50790c85e312) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Node.js v18.19.1 too old, requires >=22.15`
- 0.3 min: `pnpm not in PATH, lockfile updated by older pnpm`

Attempt 2:

- 5 min: `Node.js v18.19.1 (below required >=22.15.0); pnpm not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
