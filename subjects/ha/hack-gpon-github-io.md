# hack-gpon.github.io

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/hack-gpon/hack-gpon.github.io, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/hack-gpon-github-io

## Pinned environment

- Project commit: `966d037feb4f6aa428b64c7945191bc0530e4014`
- Test commit: `966d037feb4f6aa428b64c7945191bc0530e4014`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 6.5 to 19.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 6.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/5cf5d555-90cd-44b8-b142-d6f5ac83bbe5) |
| 2 | fail | 20 | n/a | 19.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ae816044-9999-4fa5-8df4-c461cfb792f2) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `npm run build exited 1 after VitePress completed: sharp@0.35.6 utility.mjs used 'import ... with { type: "json" }', which Node 18.19.1 cannot parse (SyntaxError: Unexpected token 'with')`
- 2 min: `npm test exited 1 with 53 of 134 tests failing with 'crypto is not defined' because Node 18.19.1 does not expose Web Crypto as a global`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
