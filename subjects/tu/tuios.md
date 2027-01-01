# tuios

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Gaurav-Gosain/tuios, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/tuios

## Pinned environment

- Project commit: `94dbf2bd82b340684e405d459b2abf9dba7669ff`
- Test commit: `94dbf2bd82b340684e405d459b2abf9dba7669ff`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 21.6 to 23.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 16 | 22.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0c1bb86d-f180-4c56-8b71-fa6ba949fa94) |
| 2 | pass | 100 | 8 | 23.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a281dcee-2cfd-4c96-b16c-92e7b578db4f) |
| 3 | pass | 100 | 3.5 | 21.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/0d06c240-c416-434f-ab57-55b990135ca5) |

## What was observed on a clean machine

Attempt 3:

- 1.5 min: `Go compiler not found in container (no root for apt, no nix)`
- 1 min: `Flaky timing test: TestPacedCoalescerStillEmitsAfterTheFloodStops in internal/terminal failed on async write race`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
