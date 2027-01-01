# SimpleEnglish

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AminBlg/SimpleEnglish, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/simpleenglish

## Pinned environment

- Project commit: `32ea2d3f4404bfbff162c1861e5ae4f1bcc628b3`
- Test commit: `32ea2d3f4404bfbff162c1861e5ae4f1bcc628b3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 1.5 to 13 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 13 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4649b2b0-7052-4f72-be44-686f4d629100) |
| 2 | pass | 100 | 0 | 4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8ac73782-e5bf-423e-bac5-6d0fc3bc3633) |
| 3 | pass | 100 | 4 | 1.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/7250e880-69a8-43ee-b3bb-9f1832261345) |

## What was observed on a clean machine

Attempt 3:

- `npx skills add AminBlg/SimpleEnglish fails: skills CLI requires Node.js >= 22.20.0 but container has v18.19.1; node:zlib lacks crc32 export`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
