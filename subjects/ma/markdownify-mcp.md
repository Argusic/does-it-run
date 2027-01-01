# markdownify-mcp

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zcaceres/markdownify-mcp, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/markdownify-mcp

## Pinned environment

- Project commit: `024f97cea9a94cd842c445eea4503c442c79bd71`
- Test commit: `024f97cea9a94cd842c445eea4503c442c79bd71`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.9 to 8.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 8.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/6cc36db5-1f35-47f6-a05b-7124909665ff) |
| 2 | pass | 100 | 1.5 | 7.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ae5abb36-c63d-44ce-ad73-158fe7d462a8) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `repmomix shebang uses 'node' but Node 18 can't run repomix (needs Node 20+); all 11 fromRepo tests failed`

Attempt 2:

- 0.5 min: `bun not pre-installed`
- 1 min: `repomix fails on Node.js 18 with 'Invalid regular expression flags'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
