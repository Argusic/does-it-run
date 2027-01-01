# vscode-cosmosdb

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/microsoft/vscode-cosmosdb, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/vscode-cosmosdb

## Pinned environment

- Project commit: `14958318b3dfeaed85ca7e370618051a79a5e19e`
- Test commit: `14958318b3dfeaed85ca7e370618051a79a5e19e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 8.6 to 17.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 35 | 17.2 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1d327041-09a8-4201-acad-3b602aa2f3a8) |
| 2 | pass | 100 | 9 | 8.6 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/43273c2b-1fef-4f50-a9ad-83cf625f08be) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `System Node.js v18.19.1 is below the project's required Node >=24.15 (nvmrc: 24.15)`

Attempt 2:

- 3 min: `Container has Node.js v18.19.1, project requires >=24.15`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
