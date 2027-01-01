# arroyo

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ArroyoSystems/arroyo, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/arroyo

## Pinned environment

- Project commit: `0630bece757a867844f0056dd4fccb1a56cd9830`
- Test commit: `0630bece757a867844f0056dd4fccb1a56cd9830`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 43.6 to 57.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 49.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/cff9cfe9-61e2-413a-abbc-c4ca77f54761) |
| 2 | pass | 100 | 25 | 43.6 | 8 | 8 | standard | not yet reviewed | [run](https://argusic.com/run/e5576039-70fc-447d-8c3d-003c28d57f85) |
| 3 | fail | 20 | n/a | 57.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7afd400a-ae5b-4ef1-aa4f-04ac9840962a) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Missing Rust toolchain`
- 3 min: `libclang not found for bindgen (zstd-sys)`
- 5 min: `clang cannot find stddef.h header`
- 2 min: `protoc binary not found for protobuf in arroyo-rpc`
- 2 min: `curl/curl.h missing for librdkafka compilation`
- 5 min: `PostgreSQL not available for arroyo-api build script`
- 1 min: `webui/dist not built, blocking RustEmbed macro`
- `6 tests fail (Kafka/MQTT timeout)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
