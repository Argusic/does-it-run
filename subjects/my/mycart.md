# mycart

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/shurco/mycart, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/mycart

## Pinned environment

- Project commit: `c3987312b72f222f4f0ad5507164bad67fe067be`
- Test commit: `c3987312b72f222f4f0ad5507164bad67fe067be`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.5 to 7.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 7.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/8798bcb9-28e2-4ca2-b2cf-e00ea5468294) |
| 2 | pass | 100 | 7 | 5.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/69b41e78-49cb-4a41-9c1c-b52e74ccf2aa) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go binary not installed in environment`
- 1 min: `Package github.com/shurco/mycart/docs/swagger could not be resolved , Swagger docs not generated`
- 3 min: `Frontend build directories (admin/build, site/build) missing , Go :go:embed directive failed`
- 2 min: `npm ci failed due to Node.js v18 engine requirements and dependency lock conflicts`

Attempt 2:

- 2 min: `Go 1.26.1 not found in PATH`
- 2 min: `Bun not found in PATH`
- 2 min: `docs/swagger package missing (gitignored generated files)`
- 1 min: `Frontend builds fail with node:util styleText under Node.js 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
