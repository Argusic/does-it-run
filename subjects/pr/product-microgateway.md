# product-microgateway

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/wso2/product-microgateway, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/product-microgateway

## Pinned environment

- Project commit: `7f01aaeae542c8f659a81b6bb506688c1651c806`
- Test commit: `7f01aaeae542c8f659a81b6bb506688c1651c806`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 17.5 to 24.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 25 | 24.5 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2eb218ca-3e30-49fd-885f-6a63eda5c01b) |
| 2 | pass | 100 | 17 | 17.5 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/7f6aa242-ee50-4081-9c87-f57a21cad5fc) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `JDK 11 not available in container`
- 2 min: `Maven not available in container`
- 5 min: `Go (golang.org) not available in container`
- 5 min: `Missing config.toml/log_config.toml for adapter tests`

Attempt 2:

- 3 min: `golint failed: comment on exported function StartPrometheusMetricsServer should be of the form '// StartPrometheusMetricsServer ...'`
- 1 min: `build.sh: golint command not found after go install`
- 1 min: `build.sh: go vet -c=5 flag invalid in Go 1.18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
