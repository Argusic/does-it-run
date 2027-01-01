# reactivesearch-api

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/appbaseio/reactivesearch-api, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/reactivesearch-api

## Pinned environment

- Project commit: `8d9acac8b4c0f24b86f6c91bc44e4f8bba157b7b`
- Test commit: `8d9acac8b4c0f24b86f6c91bc44e4f8bba157b7b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 16.8 to 25.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 16 | 16.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/fca308b3-9c24-4b90-a870-0d09bc469930) |
| 2 | pass with mocks | 92 | 18 | 25.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/a899b54e-0586-463d-9a62-26e95440fe7a) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go (Golang) not pre-installed in the container`
- 1 min: `Initial build with Tier=test failed - 'invalid plan encountered: test'`
- 3 min: `Pipeline plugin requires Elasticsearch; server fails without ES_CLUSTER_URL`
- `Rules plugin test (TestRunScript) has a pre-existing test failure unrelated to install`

Attempt 2:

- 8 min: `GetClusterType() used uninitialized global client7 causing nil pointer dereference in querytranslate tests`
- 10 min: `OpenSearch process was killed between shell commands (daemonized process did not survive parent shell exit)`
- 3 min: `Go toolchain not available in the container`
- 2 min: `Java not available (required for OpenSearch)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
