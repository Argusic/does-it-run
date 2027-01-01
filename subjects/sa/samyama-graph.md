# samyama-graph

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/samyama-ai/samyama-graph, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/samyama-graph

## Pinned environment

- Project commit: `fb00fac1f92d0208e2166dcdbfdef804758d82fb`
- Test commit: `fb00fac1f92d0208e2166dcdbfdef804758d82fb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 40.7 to 59 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 28 | 40.7 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/1784c03c-263c-4e86-81f5-4f8b7504c639) |
| 2 | pass | 100 | 52 | 59 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/f4ca40ae-d93b-41ca-9b99-08b72574c55d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `rustc/cargo not found in container`
- 5 min: `libclang not found - librocksdb-sys bindgen fails`
- 3 min: `libtinfo.so.5 missing from container`
- 1 min: `libtinfo.so.6 lacks NCURSES_TINFO_5.0.19991023 symbol needed by clang`
- 1 min: `clang cannot find stdbool.h`
- 2 min: `disk full (28G debug artifacts)`

Attempt 2:

- 3 min: `rustc not found in container`
- 5 min: `libclang not found for librocksdb-sys bindgen`
- 1 min: `broken symlinks in extracted clang packages`
- 2 min: `stdbool.h not found by clang`
- 2 min: `disk full during debug test build (29GB on 40GB overlay)`
- `SIGSEGV/Bus error during test linking due to disk full`
- 1 min: `server background process not staying up`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
