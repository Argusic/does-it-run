# xiaozhi-esp32

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/78/xiaozhi-esp32, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/xiaozhi-esp32

## Pinned environment

- Project commit: `88ce5d2c95828bed656b0767f795426400db3a97`
- Test commit: `88ce5d2c95828bed656b0767f795426400db3a97`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 12.3 to 35.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | 0 | 12.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/319a334d-a0ae-4853-8aa6-33514517b345) |
| 2 | pass | 100 | 14.2 | 33.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/394531fb-99bb-4942-a3b3-e46ae62992a7) |
| 3 | pass | 100 | 36 | 35.4 | 1 | 1 | standard | reviewed on 2026-12-28 | [run](https://argusic.com/run/3bb4f3c1-727d-49a1-896e-55cbc7f84b79) |

## What was observed on a clean machine

Attempt 1:

- 6 min: `CI workflow file used 'python' which is not available in this container (only 'python3')`
- `ESP-IDF v6.1 toolchain not installed , cannot cross-compile firmware`

Attempt 2:

- 3 min: `ESP-IDF build failed with OOM: 'make -j 194' on 4-core system caused cc1plus to be killed`
- 2 min: `ESP-IDF SDK not installed`

Attempt 3:

- 3 min: `Missing 'python' symlink (only 'python3' exists) caused test_ci_selection WorkflowDiffTests to fail with exit code 127`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
