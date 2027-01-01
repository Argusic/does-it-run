# open-artifacts

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/openartifactsai/open-artifacts, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/open-artifacts

## Pinned environment

- Project commit: `33e27f9ee35539ecdf2e69d627711ff995573ddc`
- Test commit: `33e27f9ee35539ecdf2e69d627711ff995573ddc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 25.7 to 48.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.2 | 25.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ccaf19e0-3785-4a68-a666-4e11381e1ee0) |
| 2 | pass | 100 | 50 | 48.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3967784a-4261-4d79-9f3c-a15b77346dba) |

## What was observed on a clean machine

Attempt 1:

- 6.1 min: `rename dir over non-empty dir used ENOTEMPTY but real fs returns EEXIST`
- 5.4 min: `stopChild/endProcess tests cancelled by parent: timers were unref'd, couldn't keep event loop alive with mock child`

Attempt 2:

- 10 min: `TypeScript typecheck (npm run typecheck) runs out of memory with default heap and requires --max-old-space-size=8192 to complete; even then it took over 10 minutes and was not verified to completion within the time budget.`
- `npm test reported 1 test failure in daemon's stopChild / endProcess subtests about child process management timing.`
- `daemon tests took ~280 seconds to complete due to sequential test-concurrency=1 mode, causing npm test to take ~313 seconds total.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
