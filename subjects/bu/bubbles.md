# bubbles

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/charmbracelet/bubbles, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/bubbles

## Pinned environment

- Project commit: `c3bde0d166c2ca607d9864493453fd77bdcae7e4`
- Test commit: `c3bde0d166c2ca607d9864493453fd77bdcae7e4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 0.9 to 7.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 7.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/fabd0994-a080-4faa-b08d-388a6bab71fc) |
| 2 | pass | 100 | 3.5 | 3.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ff183275-0030-4b4f-9b25-08c7b9083236) |
| 3 | pass | 100 | 4 | 0.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fa4a1685-75ae-4a68-bd5e-6bbfaad41965) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `No Go compiler on system`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
