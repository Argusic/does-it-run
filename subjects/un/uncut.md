# uncut

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Balanov/uncut, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/uncut

## Pinned environment

- Project commit: `0beea8f7a25ba340512ed4f5ce3b80f6b8ffe063`
- Test commit: `0beea8f7a25ba340512ed4f5ce3b80f6b8ffe063`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.7 to 2.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 2.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0df8ea53-447d-4ec6-85fe-490511c5f358) |
| 2 | pass | 100 | 1 | 1.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1b9c5598-691e-4930-a6d9-6e6b7a7a8ff3) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Go 1.26.5 compiler not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
