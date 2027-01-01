# USearch

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/unum-cloud/USearch, licensed Apache-2.0, written in C++.

Evidence and recordings: https://argusic.com/subject/usearch

## Pinned environment

- Project commit: `f91fe5bc000222aa1af6e91daf78c2bb20b0c90e`
- Test commit: `f91fe5bc000222aa1af6e91daf78c2bb20b0c90e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6 to 18.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 18 | 18.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/0fd3d717-8a1c-4f00-aba3-cddfd782f93f) |
| 2 | pass | 100 | 3.5 | 7.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/0c60f7ff-a682-4d6b-9e30-7954fe7aa499) |
| 3 | pass | 100 | 0.5 | 6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2b1c14c0-7432-4be3-93c4-d33932ba814f) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Python.h not found (python3-dev not installed) preventing C++ extension build from source`
- 4 min: `usearch.sqlite_path() referenced non-existent binary for SQLite extension`

Attempt 2:

- 2.5 min: `Python.h: No such file or directory during pip install`
- `test_sqlite_minimal_json_cosine_vector_search FAILED - sqlite3.OperationalError: libsqlite3.so cannot open shared object file`

Attempt 3:

- 2 min: `Building from source (editable install) failed: missing python3-dev headers (Python.h)`
- 1 min: `JavaScript npm install failed: missing numkong.gypi submodule`
- 0.5 min: `SQLite extension tests fail: no prebuilt sqlite extension binary`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
