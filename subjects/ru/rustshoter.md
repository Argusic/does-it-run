# RustShoter

**Verdict: could not verify.** Argusic Score 50 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Ubronies/RustShoter, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/rustshoter

## Pinned environment

- Project commit: `5a9b226e7e12ca321e9e086d561b9c2f824f7381`
- Test commit: `5a9b226e7e12ca321e9e086d561b9c2f824f7381`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 2; wall time 61.1 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0fa2050d-e5d4-40c1-9a0a-62aff6eded11) |
| 2 | fail | 50 | 90 | 61.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/4ad1a40c-8a7b-40e3-8683-07397e03bb68) |

## What was observed on a clean machine

Attempt 2:

- 8 min: `Rust toolchain not installed`
- 8 min: `Missing fontconfig dev headers (yeslogic-fontconfig-sys requires fontconfig.pc)`
- 15 min: `windows-future crate uses Windows-only functions (IMarshal) on Linux`
- 3 min: `Initial native cargo check failed due to missing x86_64-unknown-linux-gnu std library`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
