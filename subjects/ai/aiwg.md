# aiwg

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jmagly/aiwg, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/aiwg

## Pinned environment

- Project commit: `21935112bc5795b23c826c5d693185b40a2296b3`
- Test commit: `21935112bc5795b23c826c5d693185b40a2296b3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 9 to 30.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 30.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b6e26a5b-aa58-4d63-b519-05665297a312) |
| 2 | pass | 100 | 2.5 | 9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ad50cd94-c8f8-4f94-bdd6-c4fe7734af07) |

## What was observed on a clean machine

Attempt 2:

- 1.5 min: `Node.js v18.19.1 on system, project requires >=20.0.0 , vitest 4 and rolldown 1.2.7 require Node 20+`
- 0.5 min: `@rolldown/binding-linux-x64-gnu optional native addon missing after npm install , vitest requires it`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
