# looot

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/loootai/looot, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/looot

## Pinned environment

- Project commit: `96158081ade695aa603eb39d3d78c3f4c6199867`
- Test commit: `96158081ade695aa603eb39d3d78c3f4c6199867`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 0.9 to 1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 11 | 0.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d7d92338-84db-4e7f-b850-2a946e22090d) |
| 2 | pass with mocks | 92 | 2 | 1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d91b0902-0239-48fb-8b58-a38d37d9e0c3) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node.js version 18.19.1 does not meet project requirement of >=24`

Attempt 2:

- 1 min: `Node.js 18 is installed but the project requires Node >=24 for native TypeScript (.ts imports). Running with Node 18 fails with ERR_UNKNOWN_FILE_EXTENSION on .ts files.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
