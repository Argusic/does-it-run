# traefik

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/traefik/traefik, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/traefik

## Pinned environment

- Project commit: `f08964179357f5170d1bc515213b16e120d02e6d`
- Test commit: `f08964179357f5170d1bc515213b16e120d02e6d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 12.3 to 34.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 40 | 34.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ea78f397-510b-4999-a56d-c0dae9ce45ac) |
| 2 | pass | 100 | 15 | 12.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/cd824081-fd62-4fd3-8092-26784ba993e3) |
| 3 | fail | 20 | n/a | 17.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/87071b12-80b9-4ef5-a03b-826a1b0c29db) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Go 1.26.x not found in PATH`
- 2 min: `Docker not available for WebUI build - make binary fails`
- 1 min: `git describe fails - no tags in shallow clone`

Attempt 2:

- 10 min: `Go 1.26.0 toolchain not found in the container (missing /home/runner/.local/go/bin/go)`
- 3 min: `make binary failed because go env GOOS and go generate commands expected go on PATH, but only the V language compiler (confusingly also called 'v' with a 'go' shim) was present`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
