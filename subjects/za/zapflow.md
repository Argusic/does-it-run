# zapflow

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/matheusmongarde/zapflow, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/zapflow

## Pinned environment

- Project commit: `7131279bd8b60a21186644e39387e46970f5c216`
- Test commit: `7131279bd8b60a21186644e39387e46970f5c216`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.6 to 1.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 11 | 1.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e109757c-14d6-4fae-9fd9-87b7e4b37430) |
| 2 | pass | 100 | 2.3 | 1.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/205b4dbf-40e1-4b74-96a8-d5fdbc3daaa5) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18.19.1 too old (requires >=22.13.0)`

Attempt 2:

- 2 min: `Node.js v18.19.1 is below the required >=22.13.0`
- `SQLite FTS5 module not available (optional feature)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
