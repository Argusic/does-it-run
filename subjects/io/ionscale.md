# ionscale

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jsiebens/ionscale, licensed BSD-3-Clause, written in Go.

Evidence and recordings: https://argusic.com/subject/ionscale

## Pinned environment

- Project commit: `280c62670470c8090c1d7c7f78f29ca9cbdc3e5e`
- Test commit: `280c62670470c8090c1d7c7f78f29ca9cbdc3e5e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 6.5 to 7.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 18 | 6.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ba482970-bce3-47e5-8695-d934b98b9863) |
| 2 | pass with mocks | 92 | 2 | 7.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/98dc528d-b3ec-47db-99dc-0bb20322fff5) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Go was not installed in the container`
- 1 min: `Docker not available for integration tests (tests/ package)`

Attempt 2:

- 1 min: `Go not installed in container`
- 0.5 min: `go vet: slices.DeleteFunc call result not assigned in internal/mapping/mapping.go:199`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
