# prometheus

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/prometheus/prometheus, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/prometheus

## Pinned environment

- Project commit: `961c9ba40923ca4d7adf4a7a9167e56d0406df83`
- Test commit: `961c9ba40923ca4d7adf4a7a9167e56d0406df83`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 16.8 to 87.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c9839ce9-ce62-46ea-b24e-b2bd4f2093d9) |
| 2 | timeout | none | n/a | 87.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4367828f-d37f-4ce6-af5d-46a75ee72fbf) |
| 3 | pass | 100 | 16 | 16.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0a65e288-dd6d-4159-a1da-4caf3dbe04f8) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
