# siteone-crawler

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/janreges/siteone-crawler, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/siteone-crawler

## Pinned environment

- Project commit: `f3d967b190a77ff5f816b7ddab74c1a778d9dbaf`
- Test commit: `f3d967b190a77ff5f816b7ddab74c1a778d9dbaf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.1 to 16.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 13 | 16.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/3a79b588-562d-4e77-bdaf-018c4cc42c30) |
| 2 | pass | 100 | 3 | 4.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b311f77c-e0cf-4b3a-a514-dd00d304b6d1) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Rust toolchain not installed (no cargo/rustc on PATH); rust-toolchain.toml pins 1.96.0 and Cargo.toml requires Rust 1.94`
- 3 min: `First crawl against the local test site exited with 'no working URL found' and status -1:CONN-FAIL`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
