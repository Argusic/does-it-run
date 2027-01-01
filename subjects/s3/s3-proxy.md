# s3-proxy

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/oxyno-zeta/s3-proxy, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/s3-proxy

## Pinned environment

- Project commit: `91139410df6fc1c90c0ebe0255ead7bb954ccab8`
- Test commit: `91139410df6fc1c90c0ebe0255ead7bb954ccab8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.2 to 3.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 2.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5ec87e01-68d3-468a-a38e-c2a791da31ef) |
| 2 | pass | 100 | 4.5 | 3.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8a3f39ce-1d89-4976-8aa4-8b2e1e02c0bc) |

## What was observed on a clean machine

Attempt 2:

- 4.5 min: `Go 1.27 not pre-installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
