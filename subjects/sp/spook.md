# spook

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/frenck/spook, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/spook

## Pinned environment

- Project commit: `532d371c18bfc1f602d5d3064ba60c388e27df5a`
- Test commit: `532d371c18bfc1f602d5d3064ba60c388e27df5a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 0.4 to 2.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 2.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/04b1c4eb-2fc4-4c50-99d3-5f67f3c2da55) |
| 2 | fail | 20 | n/a | 0.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f11fb649-2fac-4f54-96cc-13d6ca97077d) |
| 3 | pass | 100 | 1.5 | 2.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9cf89d6f-3197-4b29-82f9-f385cd0335e5) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
