# pocketbase

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pocketbase/pocketbase, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/pocketbase

## Pinned environment

- Project commit: `5cec579da984436a258602a46a96302fbd31f77c`
- Test commit: `5cec579da984436a258602a46a96302fbd31f77c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4.2 to 19.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 19.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/dcbbaab8-28ab-4865-ac34-888d07971e4e) |
| 2 | pass | 100 | 4 | 4.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/76b1a4c2-f5f8-44e3-bbea-ad32096151bb) |
| 3 | pass | 100 | 5 | 4.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/85cdc8ad-14b6-4ee2-9ae8-e7380f2c3a2f) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Go 1.27+ compiler not found on system`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
