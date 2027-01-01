# httpmq

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sysulq/httpmq, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/httpmq

## Pinned environment

- Project commit: `3f9faebf567cfc6ad769ce7d88a0d0a2ccc52330`
- Test commit: `3f9faebf567cfc6ad769ce7d88a0d0a2ccc52330`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4 to 4.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5.2 | 4 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/ccbf3231-4174-4270-9c75-8f488c7574a2) |
| 2 | pass | 100 | 2.5 | 4.2 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bdcfa6f3-dc56-4131-b810-b864fb6b9c70) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `Go toolchain not installed in container , had to download go1.23.4 from go.dev and extract manually`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
