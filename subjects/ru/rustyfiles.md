# rustyfiles

**Verdict: could not verify.** Argusic Score 40 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gelenmedya/rustyfiles, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/rustyfiles

## Pinned environment

- Project commit: `8dba920dff59814fcd5d83124cc90a758e807a4c`
- Test commit: `8dba920dff59814fcd5d83124cc90a758e807a4c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services, real run
- Valid runs: 3; wall time 4.8 to 20 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 4.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/db62463b-c778-4860-bd29-577a553edc5f) |
| 2 | fail | 50 | 6 | 15.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/291b8c13-534a-47d7-85b1-194cc0de956e) |
| 3 | fail | 50 | 28 | 20 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/6ec8248b-b4d4-44e8-b805-92bf513e5b3f) |

## What was observed on a clean machine

Attempt 2:

- `rf-convert test 'the_target_name_is_the_sources_name_with_the_new_extension' failed: Windows-style path C:\p\IMG_0001.HEIC treated as a single filename on Linux`
- `rf-core test 'folders_to_be_deleted_have_their_open_branches_closed_and_no_watch_left' failed: asserts paths starting with C:\New folder\`
- `Windows-specific crates (rf-app, rf-win, rf-dialog, rf-shellguard, rf-elevate, rf-launcher, rf-player) cannot compile on Linux due to windows-rs/windows-future dependencies`

Attempt 3:

- `rf-convert test fails on Linux: test uses Windows path literal C:\p\IMG_0001.HEIC`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
