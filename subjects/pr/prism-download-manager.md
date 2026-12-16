# prism-download-manager

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/FortoGraphy/prism-download-manager, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/prism-download-manager

## Pinned environment

- Project commit: `b6cece3647ff7b716582ba987a7cd59bd06e17ed`
- Test commit: `b6cece3647ff7b716582ba987a7cd59bd06e17ed`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 16.5 to 18.3 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 18 | 18.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0be31255-434a-4a5d-b6fc-8274a0e521bd) |
| 2 | pass with mocks | 92 | 28 | 16.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/be9d0b8f-8cea-4f61-b287-baf36b069e29) |

## What was observed on a clean machine

Attempt 1:

- `Tauri app (prism-app) cannot build: missing libwebkit2gtk-4.1-dev system library (requires root to install)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
