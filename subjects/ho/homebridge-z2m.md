# homebridge-z2m

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/itavero/homebridge-z2m, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/homebridge-z2m

## Pinned environment

- Project commit: `6ce7b0f9f426c775d65be2f1fc38b354bd81f629`
- Test commit: `6ce7b0f9f426c775d65be2f1fc38b354bd81f629`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 1.9 to 5.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 1.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/86c4fcc5-d1e1-4feb-9e7b-8d2c4d21459a) |
| 2 | pass | 100 | 29 | 5.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/63d7029f-00e2-4bb6-821a-d5eb3934a0de) |

## What was observed on a clean machine

Attempt 2:

- 7 min: `System Node.js v18 does not satisfy engine requirement ^22 || ^24 || ^26 , vitest/rolldown fails at runtime with SyntaxError on node:util styleText not available`
- 1 min: `TypeScript build error: Cannot find module or type declarations for side-effect import of '@matter/nodejs' in @matter/main (installed under node v18, older resolution)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
