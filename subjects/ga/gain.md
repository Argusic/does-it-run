# gain

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/elliotgao2/gain, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/gain

## Pinned environment

- Project commit: `86f60f523e703276db8087d347812ce2f3ac07e2`
- Test commit: `86f60f523e703276db8087d347812ce2f3ac07e2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 0.4 to 1.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5d05d394-a026-4fcf-99c8-aff17a1ce5d7) |
| 2 | fail | 20 | n/a | 0.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f30f4c20-98ed-4797-8bcf-95a5924f5ddc) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
