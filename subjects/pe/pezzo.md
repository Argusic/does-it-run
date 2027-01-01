# pezzo

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pezzolabs/pezzo, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/pezzo

## Pinned environment

- Project commit: `0787e3c037ad24544c2d3e6842507c3e7461a1de`
- Test commit: `0787e3c037ad24544c2d3e6842507c3e7461a1de`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run, no run possible
- Valid runs: 3; wall time 10.9 to 19.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 7 | 19.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d12c3437-f075-4d73-a83e-a28b9a3abaef) |
| 2 | pass | 100 | 19 | 19.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5be51526-8f85-4d86-ad96-a527b01d6ffa) |
| 3 | fail | 20 | n/a | 10.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0e8e46d4-fafb-419d-b99a-b1d86a10d0e8) |

## What was observed on a clean machine

Attempt 1:

- `No Docker in container, so PostgreSQL/ClickHouse/Redis/Supertokens infra not available for true end-to-end startup`
- `Prisma cannot connect to PostgreSQL on port 5432 (no Postgres running)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
