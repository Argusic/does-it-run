# hcom

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/aannoo/hcom, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/hcom

## Pinned environment

- Project commit: `67799869c8fd38ad4e37fa6dbfbcf2eb0defcf9e`
- Test commit: `67799869c8fd38ad4e37fa6dbfbcf2eb0defcf9e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.5 to 11.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 3.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/914fd5a9-425f-4923-9208-9bcd1fd8b669) |
| 2 | pass | 100 | 8 | 11.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d0b440c7-e89f-4c7a-a0a9-599b235fb2db) |

## What was observed on a clean machine

Attempt 1:

- `One flaky test (tui::db::tests::reconnects_when_database_is_replaced_during_or_after_open) panics on 'Option::unwrap()' on None in CI-style parallel runs; passes individually`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
