# CLIProxyAPI

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/router-for-me/CLIProxyAPI, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/cliproxyapi

## Pinned environment

- Project commit: `a2976eb8a303f11b4ea5177bce9f9ff752634dfc`
- Test commit: `a2976eb8a303f11b4ea5177bce9f9ff752634dfc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 15.3 to 21.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 17.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/9a2d8432-08aa-496c-be08-76b19b8680bb) |
| 2 | pass | 100 | 15 | 15.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/15d1d787-3dc9-4c37-ae10-fd0a2ff25d9a) |
| 3 | pass | 100 | 2 | 21.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/babf5813-3a00-4ac6-a61b-6080d44a3d24) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not installed in container`
- 3 min: `Test TestServiceCatalogStartupAndConfigReload failed (defer cleanup set Home.Enabled=true causing Devin catalog to be disabled)`

Attempt 2:

- 2 min: `Go 1.26+ not installed in container`
- 5 min: `Test TestServiceCatalogStartupAndConfigReload failing: deferred cleanup used home=true which disabled Devin catalog loading`

Attempt 3:

- 2 min: `Go 1.26.0 not pre-installed in container`
- 18 min: `TestServiceCatalogStartupAndConfigReload failed: defer cleanup set Home.Enabled=true which disabled devin catalog updater`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
