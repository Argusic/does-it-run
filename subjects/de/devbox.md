# devbox

**Verdict: runs with mocks.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rudderlabs/devbox, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/devbox

## Pinned environment

- Project commit: `fc2b4270eb803404281e352bb79394a54d28c723`
- Test commit: `fc2b4270eb803404281e352bb79394a54d28c723`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 4.9 to 8.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1 | 8.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c11b31ef-d3b9-4b56-a3b5-39706a76f6d1) |
| 2 | pass with mocks | 88 | 10 | 4.9 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/ea2fcba0-c60f-4eea-ad55-7db5e6b1251e) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `8 control-plane tests fail: no PostgreSQL 18 database available in container`

Attempt 2:

- 1 min: `Helm not in PATH; chart tests (162) could not run initially`
- 1 min: `bun not found in PATH`
- 1 min: `uv not found in PATH`
- 1 min: `unzip not in container; bun.sh installer failed`
- `No Postgres database available; ~40 control-plane DB tests skipped`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
