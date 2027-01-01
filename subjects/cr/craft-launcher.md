# craft-launcher

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/storytold/craft-launcher, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/craft-launcher

## Pinned environment

- Project commit: `7c7271e5f62975326d0add2dcf31f03096be4189`
- Test commit: `7c7271e5f62975326d0add2dcf31f03096be4189`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 18.2 to 24.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 18 | 18.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/78c36ce1-6be3-4b49-b2c3-fbca70632302) |
| 2 | pass | 100 | 19 | 20 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/3aca5075-488c-4884-9004-fca15807fac1) |
| 3 | pass | 100 | 10 | 24.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/12f08cf6-24ed-4082-b66b-5dc0870c9e43) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `rustc not found in PATH`
- 2 min: `rustc 1.90 does not support egui 0.36 (requires 1.95+)`

Attempt 3:

- 5 min: `Rust toolchain not installed in container`
- 1 min: `wasm32 target not present`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
