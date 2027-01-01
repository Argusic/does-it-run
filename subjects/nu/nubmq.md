# nubmq

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nubskr/nubmq, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/nubmq

## Pinned environment

- Project commit: `85cebdff2bdc397d8cf48ff6468337ec660f1157`
- Test commit: `85cebdff2bdc397d8cf48ff6468337ec660f1157`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.6 to 7.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 7.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/096117d0-c06c-43a9-97c8-fd3d29fdf366) |
| 2 | pass | 100 | 8.5 | 4.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/b2d7d9e0-b43d-4442-8ab7-a2c79e3cdb0f) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go 1.23.4 runtime not found in container`

Attempt 2:

- 1.5 min: `Missing 'go' binary in container`
- 5 min: `Missing dependency: github.com/nubmq/set is a private/fake package that doesn't exist`
- 0.5 min: `Missing netcat (nc) for quick TCP testing`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
