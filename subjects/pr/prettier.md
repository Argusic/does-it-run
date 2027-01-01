# prettier

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/prettier/prettier, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/prettier

## Pinned environment

- Project commit: `5927216227411bc2cdaf30d50559e0a475ab4832`
- Test commit: `5927216227411bc2cdaf30d50559e0a475ab4832`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 7.1 to 17.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.2 | 7.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7fea0a6d-d0fc-4e62-b6ea-911c9cbde322) |
| 2 | pass | 100 | 1.36 | 17.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f95c7719-dfa2-4799-8f84-b4bc00824c71) |
| 3 | pass | 100 | 1 | 13 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/824dc936-950e-414d-a16b-8f64cb831fe2) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `Node.js v18.19.1 provided but engine requires >=22`
- `Yarn not installed`
- 2 min: `7 integration tests for TypeScript config files failed because --experimental-strip-types was not passed to forked worker`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
