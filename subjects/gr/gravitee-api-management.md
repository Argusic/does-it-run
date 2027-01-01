# gravitee-api-management

**Verdict: runs.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gravitee-io/gravitee-api-management, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/gravitee-api-management

## Pinned environment

- Project commit: `8e781f91365e4b7f1956f71ad477776bc54a0c74`
- Test commit: `8e781f91365e4b7f1956f71ad477776bc54a0c74`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 37 to 48.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 23 | 37 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0356a3ff-3aa1-45cc-9077-63ce8a5f9029) |
| 2 | pass with mocks | 92 | 48 | 48.7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/e2e8fbf0-34da-47b4-a975-38f747cb960c) |

## What was observed on a clean machine

Attempt 1:

- `Maven build missing required enterprise artifacts (com.graviteesource.gamma.module and several io.gravitee.policy packages) for distribution assembly`

Attempt 2:

- 5 min: `No Java, Maven, or Yarn pre-installed in the container`
- 3 min: `Yarn 1.22.22 from npm rejected by project (requires 4.1.1 via Corepack)`
- 1 min: `Gamma UI nx-build failed (requires Angular/Nx build toolchain)`
- `Distribution build failed - proprietary Gamma dependencies not available (com.graviteesource.gamma.module jars)`
- `Repository/reporter tests failing (MongoDB, JDBC, Redis, Elasticsearch) - require Docker via Testcontainers`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
