# infino

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/infino-ai/infino, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/infino

## Pinned environment

- Project commit: `a75196bbe2630d482ff27c5343f9aeeb85fcb9d8`
- Test commit: `a75196bbe2630d482ff27c5343f9aeeb85fcb9d8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 54.8 to 81.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 65 | 81.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8846db3c-82ef-476c-8504-714f0d9bab7f) |
| 2 | fail | 20 | n/a | 54.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3e396a94-3f16-49d4-9542-b9de587f6b7e) |

## What was observed on a clean machine

Attempt 1:

- `Integration test query::hour_shape::a_table_within_the_window_weighs_the_heads_and_answers_the_same failed: with window=SUPERFILES (48 superfiles, matching full table size), the entire table fits in one window, so the gate always reads the`
- `Unit tests (cargo test --lib) cannot compile due to memory exhaustion (SIGKILL/OOM) , the lib test binary includes all 210 #[cfg(test)] modules inline and requires >7GB RSS during linking, exceeding the 1GB container limit.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
