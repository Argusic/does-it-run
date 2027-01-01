# streamystats

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/fredrikburmester/streamystats, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/streamystats

## Pinned environment

- Project commit: `3fe751c9d182c8b069808c000914466638d12e05`
- Test commit: `3fe751c9d182c8b069808c000914466638d12e05`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 9.6 to 9.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 9.6 | 6 | 6 | standard | reviewed on 2026-12-31 | [run](https://argusic.com/run/1daa51be-cbd9-491d-b616-d7cd16bd9b8f) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Bun runtime not available in container`
- 2 min: `PostgreSQL 16 not installed in container`
- 2 min: `pgvector extension not available`
- 1 min: `PostgreSQL could not start: lock file directory /var/run/postgresql not writable`
- 1 min: `pgvector build failed: missing postgres.h header`
- 2 min: `Database locale C broke ILIKE and FTS for non-ASCII text (Cyrillic, Japanese)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
