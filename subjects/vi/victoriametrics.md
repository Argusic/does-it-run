# VictoriaMetrics

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/VictoriaMetrics/VictoriaMetrics, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/victoriametrics

## Pinned environment

- Project commit: `018bc7808882fc8c10b150486de90b22e75ac504`
- Test commit: `018bc7808882fc8c10b150486de90b22e75ac504`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 8.2 to 16.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 8.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/874322fb-7993-4113-bbfe-80121e596b39) |
| 2 | pass | 100 | 13 | 16.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e4db74ac-46bf-4ce4-8133-c93a1549fa30) |
| 3 | pass | 100 | 8 | 8.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/746481db-6985-414f-9ca8-727a85cebfcc) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `Go 1.27 not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
