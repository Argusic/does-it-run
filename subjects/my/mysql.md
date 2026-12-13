# mysql

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/go-sql-driver/mysql, licensed MPL-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/mysql

## Pinned environment

- Project commit: `789a82a35d04f8ab5a7b28707615ef8bf9d4f09b`
- Test commit: `789a82a35d04f8ab5a7b28707615ef8bf9d4f09b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 5.8 to 11.8 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 9.48 | 11.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/54b2b8e2-0aa1-4c69-8520-e6a27fb2236f) |
| 2 | pass | 100 | 6 | 5.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/b0f56b90-dc66-4636-b7af-a329649ddc73) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not found in environment`
- 5 min: `No MySQL server available in container for integration tests`

Attempt 2:

- 1 min: `Go 1.25 required but not installed in container`
- 3 min: `MySQL 8.0 server not available in container`
- 1 min: `TestLoadData failed: local_infile disabled`
- `TestConcurrent skipped without MYSQL_TEST_CONCURRENT env var`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
