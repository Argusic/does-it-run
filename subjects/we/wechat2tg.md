# wechat2tg

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/finalpi/wechat2tg, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/wechat2tg

## Pinned environment

- Project commit: `7c34f068e83930d56ca63f44c8558805b4c542e8`
- Test commit: `7c34f068e83930d56ca63f44c8558805b4c542e8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 12.2 to 12.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7.3 | 12.2 | 5 | 5 | standard | reviewed on 2026-12-31 | [run](https://argusic.com/run/aae688b0-1395-4d01-986a-ca0c6e1c611b) |

## What was observed on a clean machine

Attempt 1:

- 0.16 min: `No Rust toolchain installed`
- 1 min: `libclang missing for bindgen in silk-codec crate`
- 0.5 min: `libclang.so symlinks broken (pointing to non-extracted .so.20)`
- 0.3 min: `bindgen missing float.h (gcc include not in clang's default path)`
- 0.5 min: `libsqlite3-dev missing for sqlx SQLite feature`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
