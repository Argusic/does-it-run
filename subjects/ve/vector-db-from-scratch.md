# vector-db-from-scratch

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/skyzh/vector-db-from-scratch, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/vector-db-from-scratch

## Pinned environment

- Project commit: `7c2040aa4f1d5978403cce0803b832caea4b4602`
- Test commit: `7c2040aa4f1d5978403cce0803b832caea4b4602`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 14.5 to 23.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 14.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a64ac9d0-db9c-46a9-af15-5b0296206847) |
| 2 | pass | 100 | 2 | 23.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/bf86967e-1efc-4216-983c-c088f44ffff1) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Rust toolchain not found in container`

Attempt 2:

- 0.27 min: `No Rust toolchain installed in container (rustc, cargo not found)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
