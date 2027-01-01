# casdoor

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/casdoor/casdoor, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/casdoor

## Pinned environment

- Project commit: `0f7d6842f23fdf14f3c88df9cf842a940983a45d`
- Test commit: `0f7d6842f23fdf14f3c88df9cf842a940983a45d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 13.9 to 19.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 16 | 13.9 | 9 | 9 | standard | not yet reviewed | [run](https://argusic.com/run/930bf01f-626c-4128-8b98-a6b4965c2012) |
| 2 | pass with mocks | 92 | 20 | 19.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4db64fa4-03f5-421a-9ad7-49a31dccd856) |
| 3 | pass with mocks | 92 | 6.5 | 14.3 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/ef9c154c-24e9-49f5-9b0e-0f4ed5c7c2ae) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not found in container`
- 1 min: `conf/app.conf configured for MySQL but no MySQL server available`
- 2 min: `init_data.json does not exist (only template exists)`
- 1 min: `CreateDatabase() runs CREATE DATABASE IF NOT EXISTS which SQLite does not support`
- 1 min: `Frontend yarn install fails on Node 18 due to eslint-visitor-keys engine requirement >=20.19`
- `util.TestGetVersion fails - requires specific git history (v1.257.0 tag)`
- `certificate.TestGetClient fails - missing acme_account.key fixture`
- `xlsx.TestReadSheet fails - missing tmpFiles/example fixture`
- `object.TestGetUsers panics with index out of range - test expects DB with data`

Attempt 2:

- 1 min: `SQLite driverName must be "sqlite" not "sqlite3"`
- 2 min: `SQLite does not support CREATE DATABASE`
- 3 min: `No Go compiler in container`

Attempt 3:

- 0.5 min: `Go not installed in container`
- 0.5 min: `Yarn not installed`
- 0.1 min: `Node.js 18 too old for eslint-visitor-keys (requires ^20.19)`
- 0.3 min: `SQL driver 'sqlite3' unknown in adapter InitAdapter() - conversion to 'sqlite' only in non-UseSameDb branch`
- 0.2 min: `init_data.json template has empty user owner/name causing 'user's owner and name should not be empty' panic`
- 0.3 min: `SQLITE_BUSY errors under concurrent writes`
- 2 min: `Server crashes under rapid successive API calls (SQLite concurrency race)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
