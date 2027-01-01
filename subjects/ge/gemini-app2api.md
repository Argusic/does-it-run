# gemini-app2api

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ShawTim/gemini-app2api, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/gemini-app2api

## Pinned environment

- Project commit: `2bb97822b5aa4a5915172c4ac9b0a5f8d7f83dc6`
- Test commit: `2bb97822b5aa4a5915172c4ac9b0a5f8d7f83dc6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.9 to 4.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.1 | 4.7 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/74760be4-4e50-4a79-bcae-01ad6d79ad36) |
| 2 | pass | 100 | 0.1 | 2.9 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/801631d5-3542-4d35-bca3-ade05dbb72c2) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 does not meet engines requirement >=22`
- 1 min: `test/gateway-foundation.test.mjs line 785: Worker eval:true cannot use static import (ESM) , "Cannot use import statement outside a module" in Node 22`

Attempt 2:

- 0.3 min: `Node.js v18.19.1 installed but project requires >=22`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
