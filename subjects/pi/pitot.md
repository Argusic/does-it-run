# pitot

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/labstack/pitot, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/pitot

## Pinned environment

- Project commit: `d44494750feca4ebf48cdd3351cf08fc0c12b696`
- Test commit: `d44494750feca4ebf48cdd3351cf08fc0c12b696`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 32.9 to 41.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 41.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8197db34-2cd9-41c7-aff5-d851ffe9c3b6) |
| 2 | pass | 100 | 32 | 32.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/208217d1-f9ae-45bc-a878-0c7e98cae77a) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
