# CELERITY-panel

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ClickDevTech/CELERITY-panel, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/celerity-panel

## Pinned environment

- Project commit: `695530f204418e3d995378eb147dae36ef483256`
- Test commit: `695530f204418e3d995378eb147dae36ef483256`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 6.8 to 10.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 10.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6ae54c05-32dc-4f86-b23d-a421a345d6d9) |
| 2 | pass with mocks | 92 | 7 | 6.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8121b606-bcea-444e-a139-d12ef52cec2b) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Node.js 18 (system default) too old; project requires >=20.0.0, and ESM-native deps (@scure/base) break under Node 18`
- 3 min: `No MongoDB or Redis available in container; app requires both for startup`
- 1 min: `Initial npm install under Node 18 left native modules compiled for wrong ABI; Node 20 segfaulted on startup`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
