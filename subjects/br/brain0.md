# brain0

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Brain0-ai/brain0, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/brain0

## Pinned environment

- Project commit: `68edafc0e0cc647130232bae4f43cdc3fc099881`
- Test commit: `68edafc0e0cc647130232bae4f43cdc3fc099881`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.7 to 4.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4.5 | 4.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5c59d2ed-1022-4da4-9a68-e07cc13e824b) |
| 2 | pass | 100 | 12 | 3.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/6269612b-b051-4ab7-80c1-bd12ef32421a) |

## What was observed on a clean machine

Attempt 2:

- 4 min: `System Node.js is v18.19.1; project requires Node >= 20`
- 3 min: `Rust toolchain (rustc, cargo) not pre-installed`
- 1 min: `pnpm not available (npm install -g failed due to EACCES)`
- 1 min: `Node 20 lacks --experimental-sqlite flag needed by shared tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
