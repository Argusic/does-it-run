# pad

**Verdict: runs.** Argusic Score 97.5 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/PerpetualSoftware/pad, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/pad

## Pinned environment

- Project commit: `512343853906c858466e3e5105212de9970445df`
- Test commit: `512343853906c858466e3e5105212de9970445df`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 40.5 to 54.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 38 | 40.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/ca0c2436-2997-4076-a1ad-2f3a178c29f3) |
| 2 | pass | 95 | 44 | 54.1 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/a4402b42-3d83-42b7-b1dc-d6247fb2abe3) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not found in environment`
- 3 min: `Node.js v18 too old for project dependencies (requires ^22.22.2 || ^24.15.0 || >=26.0.0)`
- 1 min: `make build-go failed: embed.go requires web/build directory which needs web UI build first`
- 5 min: `14 tests in internal/buildtools fail due to missing ss/lsof commands`

Attempt 2:

- 2 min: `Go 1.26+ not installed`
- 3 min: `Node.js v18.19.1 too old (requires 22+)`
- 1 min: `First Node.js v22.14.0 too old for @asamuzakjp/css-color (needs ^22.22.2)`
- 5 min: `buildtools tests (TestBUG4066, TestInstallRefresh) fail: no running pad server fixture in test harness`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
