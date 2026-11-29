# designpowers

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Owl-Listener/designpowers, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/designpowers

## Pinned environment

- Project commit: `cb00757da9d554591fa78d27aa1854d60a05c4f7`
- Test commit: `cb00757da9d554591fa78d27aa1854d60a05c4f7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 1.5 to 1.5 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 1.5 | 2 | 2 | [run](https://argusic.com/run/52c6ee5b-ccf7-4311-9c3f-e33380a3f122) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Library index out of date: 10 upstream brands missing from pinned snapshot`
- 1 min: `shoot.js uses require() but package.json has type:module , ReferenceError at runtime`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
