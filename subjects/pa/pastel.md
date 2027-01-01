# pastel

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sharkdp/pastel, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/pastel

## Pinned environment

- Project commit: `01d4252aa794f1331834948f133e75c64532be46`
- Test commit: `01d4252aa794f1331834948f133e75c64532be46`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.6 to 5.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 1.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ef775691-e6d6-4ab5-9c77-2fb04b08f424) |
| 2 | pass | 100 | 2 | 5.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/6b1c6c74-50e8-4c0c-903e-f84f14f70675) |
| 3 | pass | 100 | 2.5 | 1.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c6681396-a8b4-4f70-94d2-355f74d6b07b) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `No Rust toolchain (rustc/cargo) in container PATH`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
