# dbmate

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/amacneil/dbmate, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/dbmate

## Pinned environment

- Project commit: `ab840aec5af5f83d3894893b510e3ff13e5bdd11`
- Test commit: `ab840aec5af5f83d3894893b510e3ff13e5bdd11`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.3 to 10.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 10.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c978936e-a654-4947-8dbb-2afdcf8c9e03) |
| 2 | pass | 100 | 6 | 5.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/247d8765-f7c5-469e-a2ae-d2398812d290) |
| 3 | pass | 100 | 5 | 5.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/cd0a9318-c5fe-40bf-a2e7-b242cfbdd875) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `sqlite3 CLI binary not installed on system; tests that invoke 'sqlite3' CLI for dump/load failed`

Attempt 2:

- 2 min: `go binary not found in PATH; missing Go toolchain`
- 1 min: `sqlite3 CLI not found; TestSQLiteDumpSchema failed with 'exec: sqlite3: executable file not found'`

Attempt 3:

- 2 min: `Go binary not found in container`
- 1 min: `sqlite3 CLI not found in container (required by tests for DumpSchema/LoadSchema)`
- 1 min: `FTS5 test failed because go test was run without sqlite_fts5 build tag`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
