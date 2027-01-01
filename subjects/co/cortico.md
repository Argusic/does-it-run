# Cortico

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Pal-AI-Lab/Cortico, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/cortico

## Pinned environment

- Project commit: `b094425d958a73f350cb659cb04f39cc56ea8441`
- Test commit: `b094425d958a73f350cb659cb04f39cc56ea8441`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 11.1 to 29.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 11.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/b69918f2-ce8e-4e97-840b-0e715b7f6315) |
| 2 | pass | 100 | 22 | 29.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/6e4f66df-0a9b-499a-bb3c-63b30987a6a5) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node v18.19.1 too old (needs 22+), corepack/pnpm unavailable`

Attempt 2:

- 2 min: `Node.js version 18 detected, project requires >=22`
- 1 min: `pnpm required Node >=22.13 for v11.5.0`
- 19 min: `registerHooks is not a function in node:module on Node 22`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
