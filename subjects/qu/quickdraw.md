# quickdraw

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/quickdrawjs/quickdraw, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/quickdraw

## Pinned environment

- Project commit: `40f6983b94b4aa00202087f95b41a765c82a929a`
- Test commit: `40f6983b94b4aa00202087f95b41a765c82a929a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.7 to 1.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.3 | 1.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2a74ccb0-c486-4724-9c3e-b4524a32377b) |
| 2 | pass | 100 | 1 | 1.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/059d0298-12d3-4f80-bc4c-7a2086e0b025) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Vite 7 requires Node.js >=20.19, but container has Node.js 18.19.1, so the Vite-based dev server and react-demo build cannot run`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
