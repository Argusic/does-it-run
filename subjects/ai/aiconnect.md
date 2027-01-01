# aiconnect

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tensorpass/aiconnect, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/aiconnect

## Pinned environment

- Project commit: `3e6a58879afeaeaae6d378df27ca3fd50c4d12cc`
- Test commit: `3e6a58879afeaeaae6d378df27ca3fd50c4d12cc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.4 to 4.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 3.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a45cc2e5-dab1-4d42-923e-7ae07e573350) |
| 2 | pass | 100 | 10 | 4.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0b1ccfeb-570d-4338-ba68-a6884f31cfab) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 in container does not meet engine requirement >=26 with engine-strict=true`

Attempt 2:

- 3 min: `Node.js version in container is v18.19.1 but project requires >=26`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
