# versus-incident

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/VersusControl/versus-incident, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/versus-incident

## Pinned environment

- Project commit: `aafc2d8403bc6b1cad27534b4b61cb2d0aeaa82d`
- Test commit: `aafc2d8403bc6b1cad27534b4b61cb2d0aeaa82d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 3 to 10.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 19 | 10.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/80a7a289-2405-4219-8286-efb0614a2531) |
| 2 | fail | 20 | n/a | 3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/708fe454-a21a-4f18-aa28-a8ec11e64245) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
