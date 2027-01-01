# docker-postgres-backup-local

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/prodrigestivill/docker-postgres-backup-local, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/docker-postgres-backup-local

## Pinned environment

- Project commit: `d00896ab15f6da29e0449390315a36c3bbda5082`
- Test commit: `d00896ab15f6da29e0449390315a36c3bbda5082`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4 to 6.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 6.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/caedb719-4fc6-43a0-afae-a2646685ec8a) |
| 2 | pass | 100 | 4 | 4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/26a8f9dd-a568-4dc6-a2cc-cbb4df7b5a0a) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `PostgreSQL failed to start: could not create lock file /var/run/postgresql/.s.PGSQL.5432.lock`
- 0.5 min: `pg_dumpall failed: permission denied for table pg_authid (user is not superuser)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
