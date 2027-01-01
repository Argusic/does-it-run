# OpenFlare

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Rain-kl/OpenFlare, licensed AGPL-3.0, written in Go.

Evidence and recordings: https://argusic.com/subject/openflare

## Pinned environment

- Project commit: `c3606bc6f6f0df5c4143f618db8e8c4536b1bad4`
- Test commit: `c3606bc6f6f0df5c4143f618db8e8c4536b1bad4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 14.3 to 20.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 19 | 20.4 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a1f1aed4-bad9-4027-ad81-c479320452df) |
| 2 | pass | 100 | 28 | 14.3 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/de11ecd0-b578-42d2-80cc-db865dedbdc1) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go 1.25.x not in PATH`
- 1 min: `Node 18 shipped no longer supports corepack-shim downloads`
- 1 min: `pnpm not available after corepack failed`
- 3 min: `Redis not installed`
- `PostgreSQL not available in container`
- 2 min: `Server died after background launch due to process-group cleanup`

Attempt 2:

- 5 min: `golang compiler not found in container`
- 5 min: `server crashed at startup: Redis connection refused unconditionally`
- 3 min: `pnpm not installed`
- 5 min: `Node.js 18 too old for Next.js (needs >=20)`
- 3 min: `@tailwindcss/oxide native module version mismatch (4.3.3 vs 4.3.5)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
