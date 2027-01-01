# hdfs

**Verdict: runs with mocks.** Argusic Score 82 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/wgzhao/hdfs, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/hdfs

## Pinned environment

- Project commit: `fff4e2e27763de0ac8e243f8a65b67f806e1575e`
- Test commit: `fff4e2e27763de0ac8e243f8a65b67f806e1575e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 2.4 to 2.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 72 | 1 | 2.4 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1d491a9e-d8e9-4132-b8f2-69eb7735a163) |
| 2 | pass with mocks | 92 | 4 | 2.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2e7c1306-51f0-4646-8e90-9be08c88ad38) |

## What was observed on a clean machine

Attempt 1:

- `Root-package integration tests (client_test.go, etc.) require a live HDFS cluster with namenode, test fixtures, and specific test users; none are available in this container`

Attempt 2:

- 2 min: `Go (golang) not preinstalled in container. Downloaded and installed go1.25.0 manually without root.`
- 1 min: `make hdfs fails because protoc is not installed and Makefile tries to regenerate protobuf .pb.go files.`
- `Root-package tests (client_test.go, etc.) fail because they require a live HDFS cluster , expected behavior by design.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
