# exxperts

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/EXXETA/exxperts, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/exxperts

## Pinned environment

- Project commit: `afcefef2e2ca9fe9dbb55bb095c9c0f61cb7dc90`
- Test commit: `afcefef2e2ca9fe9dbb55bb095c9c0f61cb7dc90`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 3.4 to 23.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 23.4 | 2 | 2 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/1197ce05-543d-472f-95a7-0c57e2d0d43d) |
| 2 | fail | 20 | n/a | 3.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/33c05d5e-6a2f-4e40-887c-be01f24b09f2) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 too old (project requires >=20.6.0)`
- 1 min: `Node.js v20.18.0 ESM require() error on @exodus/bytes (needs >=20.19.0)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
