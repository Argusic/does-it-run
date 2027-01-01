# 1flowbase

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/taichuy/1flowbase, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/1flowbase

## Pinned environment

- Project commit: `59dfcef66d9a320b5904712a7b07803013c13bfb`
- Test commit: `59dfcef66d9a320b5904712a7b07803013c13bfb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 18 to 42.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 42.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0ae40723-667a-49c0-9b4f-2c2bc6689931) |
| 2 | pass | 100 | 12 | 18 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/70d3d497-1a0f-493c-96e6-2e761ee342bb) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Node.js v18 present but project requires >=22`
- 1 min: `pnpm not in PATH`
- 10 min: `Rust toolchain missing`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
