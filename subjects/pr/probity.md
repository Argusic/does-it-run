# probity

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nizos/probity, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/probity

## Pinned environment

- Project commit: `fabb04968f259416645f91f3c62bc12147e714b5`
- Test commit: `fabb04968f259416645f91f3c62bc12147e714b5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.9 to 2.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 28 | 1.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8766f1c3-224d-496e-9325-a4f1161f8d0a) |
| 2 | pass | 100 | 4 | 2.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/07a0a309-e234-4d62-8d4b-05c05542d82e) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `System Node.js was v18.19.1 but the project requires node >=22`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
