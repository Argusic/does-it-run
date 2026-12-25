# devspace

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Waishnav/devspace, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/run/af907b2a-2b99-4845-af63-9916aca88202

## Pinned environment

- Project commit: `531d3f973f09f7b6b4993c9ff58f80a4514b9ba2`
- Test commit: `531d3f973f09f7b6b4993c9ff58f80a4514b9ba2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.2 to 9.1 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 4.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/af907b2a-2b99-4845-af63-9916aca88202) |
| 2 | pass | 100 | 3.2 | 9.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c5281ef2-3dc8-44d5-be8e-06953981fe55) |
| 3 | pass | 100 | 1.1 | 3.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3222893f-86ab-429f-b5bc-9f8c512a0740) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 below minimum required v22.19`

Attempt 2:

- 0.1 min: `Node v18.19.1 does not satisfy engines requirement >=22.19`

Attempt 3:

- 0.2 min: `Node.js v18.19.1 was installed but project requires >=22.19`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
