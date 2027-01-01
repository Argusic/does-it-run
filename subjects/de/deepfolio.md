# deepfolio

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AnotiaWang/deepfolio, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/deepfolio

## Pinned environment

- Project commit: `e94f6821e5196844b73728bc4b90cc5b19d2fab1`
- Test commit: `e94f6821e5196844b73728bc4b90cc5b19d2fab1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.9 to 4.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 4.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e5d066d0-ecc1-4efd-a573-81ef24694cfc) |
| 2 | pass | 100 | 4.5 | 2.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ca18a59a-e02e-45af-92f0-d4a165d12852) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 is below the project's required range (^22.23.4 || ^24.22.1 || >=26.12.1)`
- 1 min: `Node.js v22.14.0 lacks createZstdDecompress in node:zlib, crashing undici 8.14.0 on import`

Attempt 2:

- 1 min: `Node.js v18.19.1 too old (need ^22.23.4)`
- 0.5 min: `pnpm not installed`
- 0.5 min: `Build scripts blocked (esbuild, vue-demi)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
