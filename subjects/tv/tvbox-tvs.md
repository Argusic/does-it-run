# TVBox-tvs

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/yuluoos/TVBox-tvs, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/tvbox-tvs

## Pinned environment

- Project commit: `d22d97ec7fde608619d3b1fb207440c6e323e02e`
- Test commit: `d22d97ec7fde608619d3b1fb207440c6e323e02e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1.6 to 1.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.12 | 1.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fd05a91c-9be1-4f2c-92c2-02e681877ad7) |
| 2 | pass with mocks | 92 | 0 | 1.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/334614a4-99df-478a-b06b-ae12b3bd8f9a) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
