# dtm

**Verdict: runs.** Argusic Score 94 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dtm-labs/dtm, licensed BSD-3-Clause, written in Go.

Evidence and recordings: https://argusic.com/subject/dtm

## Pinned environment

- Project commit: `18146ee53bafbf094b1a5f12ca7e8a29bdb57edd`
- Test commit: `18146ee53bafbf094b1a5f12ca7e8a29bdb57edd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 12.6 to 20.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 20.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1eaa2c53-0418-4135-ac9d-7cab738cab82) |
| 2 | pass with mocks | 92 | 11 | 12.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/a162630f-a572-4ed4-b659-3990aa5b557f) |
| 3 | pass | 90 | 2 | 12.7 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/983bdc4e-539f-464d-b884-650548b32922) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go 1.22 not installed in container`

Attempt 2:

- 3 min: `Go compiler (golang-go) not installed`
- 1 min: `Full test suite requires MySQL server not in container`

Attempt 3:

- 2 min: `Go binary not installed in container`
- `Integration tests require external databases (MySQL, Redis, MongoDB) not available in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
