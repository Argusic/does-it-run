# bruno

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/usebruno/bruno, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/bruno

## Pinned environment

- Project commit: `14fc6acebfd8010b8e21bb8c7f876616ea19436e`
- Test commit: `14fc6acebfd8010b8e21bb8c7f876616ea19436e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 13 to 68.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 67 | 68.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/25a9bd08-9124-4e64-bc89-eb4c69a5feb6) |
| 2 | fail | 20 | n/a | 13 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6b679e41-a27a-4283-9538-696cddaf26eb) |
| 3 | pass | 100 | 5.2 | 17.4 | 3 | 3 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/b01a9fd8-d7bf-4030-91ca-f8e240bb39ba) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `entry.parentPath is undefined on Node 18 (bruno-sqlite generate)`
- 5 min: `crypto is not defined in worker threads (serialize-javascript via @rollup/plugin-terser)`

Attempt 3:

- 2 min: `'npm i --legacy-peer-deps' under the container-default Node v18.19.1 failed in @usebruno/sqlite generate with ERR_INVALID_ARG_TYPE: path argument must be a string.`
- 2 min: `Electron v37.6.1 aborted because the bundled chrome-sandbox helper was not root-owned with mode 4755; the root 'dev:electron' script also failed to forward '--no-sandbox'.`
- 3 min: `The first full workspace test run failed 3 bruno-electron suites because Jest could not load 'node:sqlite': No such built-in module.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
