# api-anything

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/goodnight000/api-anything, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/api-anything

## Pinned environment

- Project commit: `0a2f1c362efb27bc5cc35dc770aff4bf464fbad7`
- Test commit: `0a2f1c362efb27bc5cc35dc770aff4bf464fbad7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.7 to 16.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 16.5 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/33957b96-4b6a-48e4-b6e1-a8cd135e7227) |
| 2 | pass | 100 | 2 | 3.7 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c13c3dbc-ea1c-469c-8319-4c20e082a043) |
| 3 | pass | 100 | 5 | 3.9 | 1 | 1 | standard | reviewed on 2026-12-26 | [run](https://argusic.com/run/18884489-6e4f-455c-bb97-2c602500fa35) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node 18.19.1 installed, but project requires >= 22.13`

Attempt 2:

- 2 min: `Node.js v18.19.1 is too old (requires >=22.13.0)`

Attempt 3:

- 1 min: `Node.js v18.19.1 found, project requires >=22.13.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
