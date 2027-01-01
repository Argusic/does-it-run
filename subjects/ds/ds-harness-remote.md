# ds-harness-remote

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/liguobao/ds-harness-remote, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/ds-harness-remote

## Pinned environment

- Project commit: `5420cdce11feeef9a7a667c8b58e30b499e68fd2`
- Test commit: `5420cdce11feeef9a7a667c8b58e30b499e68fd2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 3.9 to 7.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 3.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/cadd09f1-5dcc-4d4c-9d10-fbbfbe10b085) |
| 2 | pass | 100 | 33 | 4.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/c54529d6-9534-4533-8cf7-368b3f4f4148) |
| 3 | fail | 20 | n/a | 7.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7471524a-4bd7-47ea-a05d-7c3e0aee5a78) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Host Node.js is v18.19.1, project requires v24.22.3 or v26.13.1+`
- 0.3 min: `pnpm not pre-installed`

Attempt 2:

- 2 min: `Container had Node.js v18.19.1 but project requires ^24.22.3 || >=26.13.1`
- 1 min: `pnpm not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
