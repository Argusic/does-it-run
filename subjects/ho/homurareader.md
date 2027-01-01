# HomuraReader

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Leon-Ning-san/HomuraReader, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/homurareader

## Pinned environment

- Project commit: `4b07c3c3fdb945addfe95049d9648539c9bdb01e`
- Test commit: `4b07c3c3fdb945addfe95049d9648539c9bdb01e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.9 to 4.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 93.33 | 25 | 3.9 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/509ee0d0-777f-4cc0-b2d1-10a47b876586) |
| 2 | pass | 100 | 7 | 4.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/81763a5c-7550-4a8d-bf79-cbaeed59e17e) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node.js v18.19.1 too old (requires 22+)`
- 10 min: `Rust not installed (requires >=1.87)`
- 0.5 min: `Tauri Rust backend cannot compile: missing glib-2.0 system development library (no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
