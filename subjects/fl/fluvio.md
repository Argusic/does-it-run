# fluvio

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/fluvio-community/fluvio, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/fluvio

## Pinned environment

- Project commit: `52673942c1c7364f36f2e05da972436f761243cd`
- Test commit: `52673942c1c7364f36f2e05da972436f761243cd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 19.6 to 87.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0864924e-ef6e-473f-b8ed-137a9ad8ad30) |
| 2 | timeout | none | n/a | 87.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a38c0f29-5ed4-4374-b569-72a2d2c034dd) |
| 3 | pass | 100 | 18 | 19.6 | 2 | 2 | standard | reviewed on 2026-12-26 | [run](https://argusic.com/run/3ba9b690-e71d-45ee-9acc-053954b550a6) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `Building fluvio-cluster crate fails because helm chart packages k8-util/helm/pkg_app and pkg_sys don't exist and must be generated first`
- 1 min: `LocalEnvDriver in fluvio-test-util doesn't pass skip_checks option to LocalConfig builder, causing preflight checks to fail when ~/.fluvio/local-config already exists from a prior install`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
