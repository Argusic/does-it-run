# go

**Verdict: runs.** Argusic Score 80 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/golang/go, licensed BSD-3-Clause, written in Go.

Evidence and recordings: https://argusic.com/subject/go

## Pinned environment

- Project commit: `371ba8d4f3f1af045923d00f53984f48568b7818`
- Test commit: `371ba8d4f3f1af045923d00f53984f48568b7818`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 27.6 to 27.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 3 | 27.6 | 3 | 0 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/ef2a85e6-3f6f-4166-a3e6-6e50987ff53b) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `os package TestRootConsistencyStat fails on symlink consistency check (pre-existing test issue)`
- 1 min: `runtime package TestGoroutineLeakProfile/Cockroach1462 times out (pre-existing flaky test)`
- 1 min: `archive/zip test killed by OOM (pre-existing memory issue)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
