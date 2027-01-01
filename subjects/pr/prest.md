# prest

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/prest/prest, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/prest

## Pinned environment

- Project commit: `9070bda7e9ab6b6484e04a0983b8afd61c8315e6`
- Test commit: `9070bda7e9ab6b6484e04a0983b8afd61c8315e6`
- Worker image digests: `sha256:4c3d41857be3a23db294bd830ae20afa2e3aa328c9b1acf1b30add6628aa2c66`, `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 3.8 to 21.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 17 | 21.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/5eb041f8-608e-4c57-9cc1-94d7cc468b85) |
| 2 | pass | 100 | 2 | 3.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3f0501bb-11ae-4c1d-8dfd-c4000c718e3c) |
| 3 | pass | 100 | 4 | 4.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/a35f4f9a-59ca-4220-a514-792d2a7e62a8) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go not installed in container`
- 1 min: `gcc missing for -race flag in unit tests`
- 7 min: `docker not available for integration test stack`
- 2 min: `Missing ICU/SSL runtime libs for embedded postgres`

Attempt 3:

- 1 min: `Go 1.26 required but not installed`
- 1 min: `PostgreSQL not available - no Docker or system package`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
