# rota

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/alpkeskin/rota, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/rota

## Pinned environment

- Project commit: `0b6cce3257b3b311015f94c1a1a8ce866a10ab94`
- Test commit: `0b6cce3257b3b311015f94c1a1a8ce866a10ab94`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.9 to 7.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 7.6 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/7328b5fb-5351-4c5d-8d37-5e61a591ef8b) |
| 2 | pass | 100 | 8 | 5.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7e6012c3-96a8-4b8e-bafb-0e2be5bcc5b1) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not available in the container`
- 5 min: `PostgreSQL not available in the container`
- 2 min: `Node.js 18.19.1 was too old for Next.js 16`
- 1 min: `pnpm not installed globally`
- `TimescaleDB extension not available`
- 2 min: `Server process died when parent shell exited (SIGHUP)`
- 1 min: `TestProxyHandlerTestManualImmediate and TestRecordHealthCheckConsecutiveFailures fail with duplicate key on second run`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
