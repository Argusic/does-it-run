# tidis

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tidb-incubator/tidis, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/tidis

## Pinned environment

- Project commit: `ab3bea5a7a8979d4fd01069750abcf5d5ce4e198`
- Test commit: `ab3bea5a7a8979d4fd01069750abcf5d5ce4e198`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 41.5 to 61.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 61.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/028276af-9f7d-481a-a310-e9c5c8b3a930) |
| 2 | pass | 100 | 15 | 41.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/ea1567f0-4c51-4852-8532-516c1b246f07) |

## What was observed on a clean machine

Attempt 2:

- 5 min: `grpcio-sys v0.10.3+1.44.0-patched fails to compile bundled Abseil on GCC 13: absl/strings/internal/str_format/extension.h uses uint8_t/uint64_t without #include <cstdint>`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
