# esp-v2

**Verdict: runs.** Argusic Score 94.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/GoogleCloudPlatform/esp-v2, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/esp-v2

## Pinned environment

- Project commit: `e81efd39d2c2cd1074b97fee24f50f9005bbd81a`
- Test commit: `e81efd39d2c2cd1074b97fee24f50f9005bbd81a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 11.1 to 74.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 11 | 11.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/9b4c3e51-6d7f-48b0-8d63-b7c72673be99) |
| 2 | pass with mocks | 88.67 | 73 | 74.7 | 6 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/ea1e3c27-9c3c-4882-8df0-0055a751393f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Missing clang-14 C++ compiler required for Bazel/Envoy C++ build. The .bazelrc hardcodes CC=clang-14.`

Attempt 2:

- 5 min: `Go 1.26.6 not pre-installed`
- 3 min: `Protoc not installed`
- 2 min: `Bazelisk not installed`
- 5 min: `Go proto files not generated (need bazel build)`
- 5 min: `Brotli C headers/libs missing (needed by bookstore_grpc test pkg)`
- `clang-14 not available (required by .bazelrc for C++ Envoy build)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
