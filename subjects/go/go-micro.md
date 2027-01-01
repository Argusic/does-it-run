# go-micro

**Verdict: runs.** Argusic Score 85.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/micro/go-micro, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/go-micro

## Pinned environment

- Project commit: `3791c5ec341eb2fda61637947a50e55b71bdd662`
- Test commit: `3791c5ec341eb2fda61637947a50e55b71bdd662`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 4.7 to 31.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 25 | 31.1 | 2 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/21a8a449-e013-4a89-bf69-9c8f1f51ce30) |
| 2 | pass with mocks | 92 | 2 | 25.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/236a4cdb-210b-4d55-ae79-463fc723111e) |
| 3 | pass | 85 | 3.5 | 4.7 | 4 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/20a50a02-77d9-4135-8c57-5b3aed613a25) |

## What was observed on a clean machine

Attempt 1:

- `config/source/cli: test flag parsing conflict with -test.count (pre-existing, not caused by changes)`
- `internal/harness/provider-conformance: missing .github/workflows/harness.yml CI config file (pre-existing)`

Attempt 2:

- 2 min: `consul encoding test stale expected zlib/hex values for Go 1.27.3`
- 13 min: `README.md missing required no-secret first-agent wayfinding sections and markers`

Attempt 3:

- 0.5 min: `Go 1.25 not installed`
- `README missing examples/INDEX.md link (docs wayfinding test)`
- `README missing first-agent on-ramp markers (docs wayfinding)`
- `.github/workflows/harness.yml not found (CI config, not in source tree)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
