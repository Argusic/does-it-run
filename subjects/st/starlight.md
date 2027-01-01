# starlight

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/withastro/starlight, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/starlight

## Pinned environment

- Project commit: `3ec633b8c50d3e1a6d67cae7dc4c50f80101ea41`
- Test commit: `3ec633b8c50d3e1a6d67cae7dc4c50f80101ea41`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 2.6 to 8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ee0556b9-4374-4c3c-b18a-b12c99e483df) |
| 2 | pass | 100 | 0.5 | 4.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c0e5181c-7f2a-4b83-8d77-0e1751b0e56f) |
| 3 | pass | 100 | 2 | 2.6 | 3 | 3 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/8f6a4ac8-f58f-42d6-9e5c-af8924881334) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `Node.js v18 too old (needs v22.13+)`
- `pnpm not found`
- 1 min: `tsdown build failed: unrun module not found`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
