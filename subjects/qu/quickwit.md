# quickwit

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/quickwit-oss/quickwit, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/quickwit

## Pinned environment

- Project commit: `af0591a36e16831af9a2ad9484e12465f511ef84`
- Test commit: `af0591a36e16831af9a2ad9484e12465f511ef84`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible, run with mocked services
- Valid runs: 3; wall time 28.6 to 77.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 35.9 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/e221a32c-34d0-4ff8-bd2d-e4396d0402a6) |
| 2 | fail | 20 | n/a | 77.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/cf266882-2b96-4475-945f-ccff1990eb28) |
| 3 | pass with mocks | 92 | 45 | 28.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/31203dce-9de9-49bd-ae8f-bcbfa0389990) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Rust toolchain not installed`
- 1 min: `protoc not installed`
- 4 min: `cargo-nextest not installed`
- `pre-existing test failure: test_concatenate_multiple_field returns values in wrong order`
- `Docker not available; integration tests requiring Docker services (S3, Kafka, Postgres) skipped`
- `make fmt requires nightly toolchain`

Attempt 3:

- 2 min: `protoc (protobuf compiler) not installed - quickwit-proto build.rs panics without it`
- 10 min: `serde_json_preserve_order_canary in quickwit-storage/src/lib.rs fails to compile because aws-smithy-http-client and serde_with transitively enable serde_json's preserve_order feature, making serde_json::Map an IndexMap (576 bits) instead of`
- `Two pre-existing test failures: test_concatenate_multiple_field (quickwit-doc-mapper) and test_flatten_json (quickwit-cli) - both related to JSON key ordering with preserve_order enabled`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
