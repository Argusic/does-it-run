# HomuraReader

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Leon-Ning-san/HomuraReader, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/homurareader

## Pinned environment

- Project commit: `4b07c3c3fdb945addfe95049d9648539c9bdb01e`
- Test commit: `4b07c3c3fdb945addfe95049d9648539c9bdb01e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 3.9 to 3.9 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 93.33 | 25 | 3.9 | 3 | 2 | [run](https://argusic.com/run/509ee0d0-777f-4cc0-b2d1-10a47b876586) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node.js v18.19.1 too old (requires 22+)`
- 10 min: `Rust not installed (requires >=1.87)`
- 0.5 min: `Tauri Rust backend cannot compile: missing glib-2.0 system development library (no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
