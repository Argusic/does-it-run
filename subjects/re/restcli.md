# restcli

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/restcli/restcli, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/restcli

## Pinned environment

- Project commit: `52ede6e0629a0dd13cad61f7e7b7640ecf2bca71`
- Test commit: `52ede6e0629a0dd13cad61f7e7b7640ecf2bca71`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 2.1 to 3.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 2.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ea9a23d9-9425-4956-89f6-1d2d545d7789) |
| 2 | pass with mocks | 92 | 2 | 3.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/45aaefdc-b8d6-4e3d-beb5-86689789e641) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `go was not found on PATH, so the documented Go 1.25+ build could not start.`
- 0.5 min: `The first checksum extraction command selected the OS value 'linux' instead of the archive SHA-256, so sha256sum rejected its input.`
- 0.5 min: `A verification wrapper exited 2 because ${PIPESTATUS[0]} is unavailable in /bin/sh, after restcli itself printed RUN SUCCESSFUL.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
