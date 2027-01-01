# json-server

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/typicode/json-server, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/json-server

## Pinned environment

- Project commit: `89a34a44b7a6a5311dc84f3b8a1b8b45c0905aea`
- Test commit: `89a34a44b7a6a5311dc84f3b8a1b8b45c0905aea`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.5 to 2.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 1.5 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/91987f1b-968f-471d-b846-26afb1825a79) |
| 2 | pass | 90 | 0.25 | 2.9 | 2 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/29368019-8ac5-4e52-b154-41cd6316b393) |
| 3 | pass | 100 | 5 | 2.2 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/331d5d81-ed29-499c-bc35-95fc497be834) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `Node.js v18.19.1 does not satisfy >=22.12.0 requirement; --experimental-strip-types flag not available`
- 2 min: `Cannot upgrade Node.js to v22 (no root access)`

Attempt 3:

- 3 min: `Node.js v18.19.1 does not meet requirement >=22.12.0; --experimental-strip-types flag is unavailable`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
