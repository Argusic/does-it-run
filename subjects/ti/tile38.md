# tile38

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tidwall/tile38, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/tile38

## Pinned environment

- Project commit: `a9f953e358d31bc8fc9479ad71f132b1ed752b4b`
- Test commit: `a9f953e358d31bc8fc9479ad71f132b1ed752b4b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.7 to 15.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 15.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/aa50265a-e4c1-40f9-8191-8f47d1c2114d) |
| 2 | pass | 100 | 28 | 6.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/91dceefa-5702-4f59-a945-58ebe8be875a) |
| 3 | pass | 100 | 5 | 6.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e874640f-dd6d-4ed7-9491-f35b1554bd1c) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `git describe --tags failed: no tags found in repo`

Attempt 2:

- 3 min: `go binary not installed in container`
- 1 min: `git has no tags; git describe --tags fails`

Attempt 3:

- 1 min: `Go not installed in container`
- `git describe --tags failed - no tags in repo`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
