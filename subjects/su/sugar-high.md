# sugar-high

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/huozhi/sugar-high, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/sugar-high

## Pinned environment

- Project commit: `156078fea7d75599fd74d1c411f4cda3005cbc6b`
- Test commit: `156078fea7d75599fd74d1c411f4cda3005cbc6b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.9 to 2.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.04 | 1.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/952db0b1-acfa-4d46-a807-470451c7d6fe) |
| 2 | pass | 100 | 0.2 | 2.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8d2cb339-20be-4f7d-a457-0362547a6717) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `output.isWellFormed is not a function in Node 18 (test/direct-html.test.ts, 2 tests)`

Attempt 2:

- 0.2 min: `Node 18.19.1 lacks String.prototype.isWellFormed() causing 2 test failures in direct-html.test.ts`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
