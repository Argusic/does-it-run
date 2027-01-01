# compose-action

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/hoverkraft-tech/compose-action, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/compose-action

## Pinned environment

- Project commit: `4596b50939ca2354bdbed9c71f1f68a5ccbf22f9`
- Test commit: `4596b50939ca2354bdbed9c71f1f68a5ccbf22f9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 1.1 to 2.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3 | 2.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/7de7997a-e6f8-402b-97b7-d21098a96b34) |
| 2 | pass with mocks | 92 | 1 | 1.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1b12cd2c-f7e3-4d24-ad1d-9a331f9b5347) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node 18 insufficient; project requires >=24`
- 0.5 min: `Stale node_modules_bak polluted vitest discovery (23 false test failures)`

Attempt 2:

- 1 min: `Container had Node 18 but project requires Node >=24`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
