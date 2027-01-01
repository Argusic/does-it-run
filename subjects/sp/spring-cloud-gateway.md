# spring-cloud-gateway

**Verdict: runs.** Argusic Score 80 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/spring-cloud/spring-cloud-gateway, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/spring-cloud-gateway

## Pinned environment

- Project commit: `88a92c065767a20a5d37753437d15975a8c06c28`
- Test commit: `88a92c065767a20a5d37753437d15975a8c06c28`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 31 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 68.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4265adc7-0d18-4625-94be-04161fbe1970) |
| 2 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8123f2e7-7f3f-4ef7-b6de-64272ed084a4) |
| 3 | fail | 60 | 6.7 | 31 | 3 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a0e891c1-6eff-4f1e-b202-323ed7fef27d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `No Java JDK found in container`
- 4 min: `StreamRoutingFilterTests uses Testcontainers (RabbitMQ) but lacks @Tag("DockerRequired"), causing container fetch error`
- 2 min: `All 19 WebMVC test classes use HttpbinTestcontainers requiring Docker, causing 105 test errors`

Attempt 3:

- `StreamRoutingFilterTests.initializationError - Docker required for RabbitMQ testcontainer, not available in this environment`
- `105 test errors in spring-cloud-gateway-server-webmvc module - all caused by Testcontainers requiring Docker for httpbin and other containers`
- `Sample app jar fails at runtime due to kotlin.Unit NoClassDefFoundError - kotlin-stdlib marked optional=true so not included in fat jar`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
