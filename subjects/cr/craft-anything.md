# craft-anything

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/storytold/craft-anything, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/craft-anything

## Pinned environment

- Project commit: `5a45b3cd781110ece57c16f369fdf6fd4684d0e4`
- Test commit: `5a45b3cd781110ece57c16f369fdf6fd4684d0e4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 46.3 to 49.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.4 | 48.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/299a9520-e23b-4d87-8d9a-5758bef70607) |
| 2 | fail | 20 | n/a | 46.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e3686afc-5879-4fe8-9b23-a6227c889d85) |
| 3 | pass | 100 | 6 | 49.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/467517df-8d6d-4654-a474-5203e2ff046a) |

## What was observed on a clean machine

Attempt 1:

- 0.1 min: `rustc and cargo were not installed in the container`
- 0.1 min: `cargo fmt --all --check failed because rustfmt was not installed in the minimal toolchain`
- 0.1 min: `cargo clippy failed because clippy was not installed in the minimal toolchain`
- 0.1 min: `The wasm32-unknown-unknown target was absent for cargo xtask wasm`

Attempt 3:

- 2 min: `Rust toolchain not installed`
- 1 min: `Disk space exhausted (38G target dir) during workspace-wide test`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
