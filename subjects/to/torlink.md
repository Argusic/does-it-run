# torlink

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/baairon/torlink, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/torlink

## Pinned environment

- Project commit: `467c0e4c6c87e1977814e9d83649968ef7d8f088`
- Test commit: `467c0e4c6c87e1977814e9d83649968ef7d8f088`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 1.8 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 4.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8b260e93-95ec-42df-a79e-f0a8abcc2ae6) |
| 2 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5953a688-749f-4360-b1bc-54567f05cb8f) |
| 3 | pass | 100 | 0.2 | 1.8 | 2 | 2 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/e291e7ec-a790-45b0-b6c0-4a3d330d8264) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `System Node.js is v18.19.1 but project requires >=22`

Attempt 3:

- 1 min: `Node.js v18.19.1 is installed system-wide but the project requires >=22`
- `WebRTC native module (node-datachannel) not built - no prebuild available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
