# cliproxyapi-dashboard

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/itsmylife44/cliproxyapi-dashboard, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/cliproxyapi-dashboard

## Pinned environment

- Project commit: `bf6c62956e454b4624b77186415adfd5bfb7d852`
- Test commit: `bf6c62956e454b4624b77186415adfd5bfb7d852`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 4.7 to 10.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 9 | 10.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/cee6beae-7a30-4b68-bec5-e908f10fc836) |
| 2 | pass | 100 | 5 | 4.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8d1b1f14-1176-4617-acb2-b1fd9c618955) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18 (bundled) is too old for Next.js 16 which requires 24+`
- 3 min: `No PostgreSQL server available (no root to apt-install)`
- `MANAGEMENT_API_KEY must be at least 16 characters`
- 1 min: `next start fails with output: standalone config`

Attempt 2:

- 2 min: `Node.js 18 (v18.19.1) incompatible with Prisma 7 requires Node ≥20.19`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
