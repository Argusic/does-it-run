# mysql

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/go-sql-driver/mysql, licensed MPL-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/mysql

## Pinned environment

- Project commit: `789a82a35d04f8ab5a7b28707615ef8bf9d4f09b`
- Test commit: `789a82a35d04f8ab5a7b28707615ef8bf9d4f09b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 5.8 to 11.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 9.48 | 11.8 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/54b2b8e2-0aa1-4c69-8520-e6a27fb2236f) |
| 2 | pass | 100 | 6 | 5.8 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/b0f56b90-dc66-4636-b7af-a329649ddc73) |
| 3 | pass | 100 | 9 | 9.5 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/4ff6888c-f219-403f-b520-20d61ee9b2a6) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not found in environment`
- 5 min: `No MySQL server available in container for integration tests`

Attempt 2:

- 1 min: `Go 1.25 required but not installed in container`
- 3 min: `MySQL 8.0 server not available in container`
- 1 min: `TestLoadData failed: local_infile disabled`
- `TestConcurrent skipped without MYSQL_TEST_CONCURRENT env var`

Attempt 3:

- 1 min: `Go 1.25+ compiler not found in container`
- 3 min: `No MySQL/MariaDB server available for integration tests`
- 2 min: `MariaDB process died when started with & (background) due to SIGHUP`
- 1 min: `TestLongData failed: 'Got a packet bigger than max_allowed_packet bytes'`
- 2 min: `TestUnixSocketAuthFail failed because --skip-grant-tables disabled auth checks`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
