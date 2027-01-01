# alma

**Verdict: runs.** Argusic Score 66.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/yetone/alma, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/alma

## Pinned environment

- Project commit: `016cde60d4a152d1e8fa574ee2d8ef9bcc4cf6f1`
- Test commit: `016cde60d4a152d1e8fa574ee2d8ef9bcc4cf6f1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 21 to 49.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 21 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/de8ed314-1d21-461b-9bf9-4fb1b4563493) |
| 2 | fail | 20 | n/a | 41.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a20fdb14-4e72-4833-ad5f-40ed3e7a7a7f) |
| 3 | pass | 80 | 5 | 49.2 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/30a19fdb-2e17-4fbf-b3de-c45b8b9a0167) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 installed but project requires v22+`
- 1 min: `Go not installed but project requires go 1.27.3`
- 1 min: `node-pty native module missing for Node v22`
- `13 vitest test files failed: 5 golden test mismatches (pre-existing, need snapshot update), 4 findRuntime tests need network for Node download, 2 activityMaintenance tests need SQLite FTS5 extension, 2 multiProvider tests need network`
- `internal/app Go test times out due to GPU rendering in headless environment`

Attempt 3:

- 20 min: `electron/remote/findRuntime.test.ts: 4 PROVISION_RUNTIME tests fail , pipeline '{ curl || wget; } | tar' gets SIGKILL with /bin/sh → dash`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
