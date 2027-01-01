# wireproxy

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/windtf/wireproxy, licensed ISC, written in Go.

Evidence and recordings: https://argusic.com/subject/wireproxy

## Pinned environment

- Project commit: `a4c5269015608fd202b61c746429ce9c278ae69e`
- Test commit: `a4c5269015608fd202b61c746429ce9c278ae69e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.4 to 5.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 5.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/125b829f-14ae-453b-8446-fbd877ece2e9) |
| 2 | pass | 100 | 6 | 5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f6b0a03a-2ecb-4d8d-adec-76789f7267ef) |
| 3 | pass | 100 | 2.2 | 2.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/2136b732-c53d-433e-83c5-3c4b8b631c9d) |

## What was observed on a clean machine

Attempt 3:

- 2.2 min: `Go 1.26+ not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
