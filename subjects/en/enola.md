# enola

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/enola-labs/enola, licensed Apache-2.0, written in C.

Evidence and recordings: https://argusic.com/subject/enola

## Pinned environment

- Project commit: `2cc26ecec1b77bcdd613241bb10469e26985b927`
- Test commit: `2cc26ecec1b77bcdd613241bb10469e26985b927`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 2.6 to 3.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.1 | 2.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/eaa9cf06-ac14-4bfb-88bc-65828353c387) |
| 2 | fail | 20 | n/a | 3.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1f7c4784-45ac-4bf7-bfab-e3e0f283dc23) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
