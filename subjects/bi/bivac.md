# bivac

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/camptocamp/bivac, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/bivac

## Pinned environment

- Project commit: `94b94349a0c458de24bf93e0eb93aa4c756f449e`
- Test commit: `94b94349a0c458de24bf93e0eb93aa4c756f449e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.9 to 9.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 1.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8d42603b-9d34-45f0-8ce0-623ad6341438) |
| 2 | pass | 100 | 9 | 9.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/47ccd541-f5c1-4db3-a205-3d4b97f53245) |

## What was observed on a clean machine

Attempt 2:

- 5 min: `Go compiler (golang) not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
