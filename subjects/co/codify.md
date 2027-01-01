# codify

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Sidiora-Labs/codify, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/codify

## Pinned environment

- Project commit: `72d51fad0a11327c6ac56388017aa32305f2f085`
- Test commit: `72d51fad0a11327c6ac56388017aa32305f2f085`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.7 to 7.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 7.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f944ce9d-a749-4ed7-a125-8a2e2e66f671) |
| 2 | pass | 100 | 2 | 6.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/7f152dcc-2552-4507-a51b-c6771f3413a4) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `libsqlite3-dev package not installed (only libsqlite3-0 runtime present)`
- 1 min: `sqlite3 CLI binary not in PATH, causing 2 integration test failures`

Attempt 2:

- 1 min: `libsqlite3-dev not installed , missing sqlite3.h header`
- 1 min: `sqlite3 CLI binary not installed , 2 integration tests required it for direct DB queries`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
