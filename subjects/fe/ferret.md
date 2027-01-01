# ferret

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MontFerret/ferret, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/ferret

## Pinned environment

- Project commit: `5238ed795fe83ee76ca359b9e7bec6b9db2ffc05`
- Test commit: `5238ed795fe83ee76ca359b9e7bec6b9db2ffc05`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4.8 to 7.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 7.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e60cf9cd-8c5f-4ccd-b3c5-438d0eafce74) |
| 2 | pass | 100 | 4 | 4.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/885387cc-ed0f-4ff7-ac88-ade072367587) |
| 3 | pass | 100 | 3.5 | 5.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/97de1335-b32a-49b0-817a-24a707826d15) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not found in container , no go binary on PATH`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
