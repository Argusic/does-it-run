# alloy

**Verdict: runs.** Argusic Score 53.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/grafana/alloy, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/alloy

## Pinned environment

- Project commit: `389e3d59e9c73ade9f91b72f35353267ded3dc29`
- Test commit: `389e3d59e9c73ade9f91b72f35353267ded3dc29`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 61.1 to 89.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 61.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f57ccb17-cdc7-41b1-9178-df52e3274ca8) |
| 2 | pass | 86.67 | 2 | 69.7 | 3 | 1 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/720ee25b-c5b8-4b73-9733-feb784e8f5cb) |
| 3 | timeout | none | 57 | 89.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3ebf8761-785b-46fe-993f-b17f9a9bb303) |

## What was observed on a clean machine

Attempt 2:

- `libsystemd-dev not available - no root to install system packages`
- `make test: alloycli test OOM-killed during parallel run (signal: killed from Go linker)`
- `make lint requires mise+task toolchain, which can't be installed due to noexec on overlay filesystem`

Attempt 3:

- 2 min: `Go 1.26.7 not installed in environment`
- `libsystemd-dev headers missing (no root to install packages)`
- `Flaky test TestEndpoint/batch_log_entries_separately_when_the_batch_wait_time_is_reached in internal/component/common/loki/client failed on first run`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
