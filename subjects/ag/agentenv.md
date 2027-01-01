# AgentENV

**Verdict: runs.** Argusic Score 69.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kvcache-ai/AgentENV, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/agentenv

## Pinned environment

- Project commit: `5843159b1eaf235a45a08a5329fc6647c6e5bc31`
- Test commit: `5843159b1eaf235a45a08a5329fc6647c6e5bc31`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services, no run possible
- Valid runs: 3; wall time 24.6 to 41.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 96 | 36 | 41.9 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/b4cd6ee8-b90f-4a40-b06b-f50e7a06e8d3) |
| 2 | pass with mocks | 92 | 5 | 41.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/513bf4e3-1241-40ad-b397-2ddf06d902fe) |
| 3 | fail | 20 | n/a | 24.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fb56f907-8fbf-4052-81c4-452f6d590fd1) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Rust toolchain not installed`
- 3 min: `libclang not found (bindgen dependency)`
- 2 min: `stdbool.h not found (rocksdb-sys dependency)`
- 1 min: `protoc not found (prost-build dependency)`
- `6 overlaybd direct-I/O tests fail in container (O_DIRECT unsupported on tmpfs)`

Attempt 2:

- 5 min: `Rust toolchain not installed`
- 10 min: `libclang not found by bindgen`
- 1 min: `protoc not found by prost-build`
- `Go not installed - services/ Go module cannot build`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
