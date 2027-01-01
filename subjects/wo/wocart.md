# Wocart

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/bighadj22/Wocart, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/wocart

## Pinned environment

- Project commit: `ed79aa9d9b12b3aa4c8128c7777fde9da12ed920`
- Test commit: `ed79aa9d9b12b3aa4c8128c7777fde9da12ed920`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.8 to 7.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 7.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d1fac959-9579-4b93-8040-0d32a5d59a00) |
| 2 | pass | 100 | 23 | 6.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/cea23ec3-5b54-4cd1-ae7a-09406eb7329f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 installed but project requires >=22.12`

Attempt 2:

- 5 min: `Node.js v18.19.1 installed but project requires >=22.12.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
