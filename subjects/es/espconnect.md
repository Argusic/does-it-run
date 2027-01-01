# ESPConnect

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/thelastoutpostworkshop/ESPConnect, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/espconnect

## Pinned environment

- Project commit: `44813dad401a1006129b6b809f49e8ff7fb12014`
- Test commit: `44813dad401a1006129b6b809f49e8ff7fb12014`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.2 to 3.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 22 | 3.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/03ecb7e1-feec-498f-bc7d-7824db9f6a24) |
| 2 | pass | 100 | 0.3 | 3.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7b487827-cfdb-48a6-98d7-c9da7b345e0c) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js system version (18.19.1) below project requirement (>=22.12.0)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
