# dynamodb-toolbox

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dynamodb-toolbox/dynamodb-toolbox, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dynamodb-toolbox

## Pinned environment

- Project commit: `551a4d8228c24b3ff916f846e5df43f5b183f0b8`
- Test commit: `551a4d8228c24b3ff916f846e5df43f5b183f0b8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 13.1 to 14.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 13.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/cbe763ee-a545-492f-85b3-5eab4161eaaf) |
| 2 | pass with mocks | 92 | 0.4 | 14.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/334051e1-7583-4ec3-b97b-90439cf3afff) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `tsc --noEmit and tsc -p tsconfig.*.json crash with 'JavaScript heap out of memory' under default heap (2 GB)`

Attempt 2:

- 2 min: `tsc --noEmit (test-type) crashed with JavaScript heap OOM on Node 18 (default 2GB limit)`
- 2 min: `npm run build (tsc) crashed with JavaScript heap OOM on Node 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
