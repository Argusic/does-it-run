# scrt

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/loderunner/scrt, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/scrt

## Pinned environment

- Project commit: `8f6ab72061deb35538901592e41e6dccec635eca`
- Test commit: `8f6ab72061deb35538901592e41e6dccec635eca`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.5 to 3.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 3.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/2c59709b-0d41-4673-8210-e4f544edd384) |
| 2 | pass | 100 | 1.5 | 2.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/72657d57-b752-4363-a7e7-93d95d4afd67) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Go compiler not pre-installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
