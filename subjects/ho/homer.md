# homer

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/homer-dashboard/homer, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/homer

## Pinned environment

- Project commit: `30e624b929400829402456f8427d26f75af7d21c`
- Test commit: `30e624b929400829402456f8427d26f75af7d21c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 2.2 to 2.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 2.2 | 3 | 3 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/9cfd130e-5b98-4354-aee4-3e73458b7a38) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 lacks 'styleText' in node:util, required by rolldown/Vite 8`
- 1 min: `pnpm not found in PATH`
- 1 min: `Rolldown native binding missing after Node.js upgrade (packages installed under v18)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
