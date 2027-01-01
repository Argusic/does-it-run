# termide

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/termide/termide, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/termide

## Pinned environment

- Project commit: `865104a3de23d648d951367028d25f877ec18673`
- Test commit: `865104a3de23d648d951367028d25f877ec18673`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 16.6 to 18.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 16.6 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/9cbf959f-c3c9-40ce-a9dd-7ceac5958262) |
| 2 | pass | 100 | 15 | 18.4 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0d72ec84-10c4-4150-b87b-9ed66b33f6bc) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `3 app::watcher tests failed: Too many open files (inotify max_user_instances=128)`
- 2 min: `13 termide-watcher crate tests failed: same inotify limit`
- 1 min: `Flaky agent-recall test: a_cancelled_search_finds_nothing_and_says_it_was_cancelled (race condition, passes in isolation)`
- `sqlite3 not installed , TUI harness demo fixture cannot run`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
