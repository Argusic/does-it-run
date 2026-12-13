# dive

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/wagoodman/dive, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/run/bc3ed8d5-487c-415e-80ae-79f6cddbd4ed

## Pinned environment

- Project commit: `e97febbeb6956b11f679f6d823762752185e3fef`
- Test commit: `e97febbeb6956b11f679f6d823762752185e3fef`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.4 to 3.3 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 2.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/bc3ed8d5-487c-415e-80ae-79f6cddbd4ed) |
| 2 | pass | 100 | 1 | 3.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3b6d6432-59f2-4871-8af7-2eb2315fa79c) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Go 1.26.8 required by go.mod but not available in container - installed Go 1.27.4 from https://go.dev/dl/go1.27.4.linux-amd64.tar.gz`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
