# owlr-ai

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/JJordan0C/owlr-ai, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/owlr-ai

## Pinned environment

- Project commit: `50a7cc3c4254f395e055f5e386d60e506c29a6fc`
- Test commit: `50a7cc3c4254f395e055f5e386d60e506c29a6fc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.9 to 13.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 18 | 2.9 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/95a4645e-9d71-404d-97b1-fe2d01913878) |
| 2 | pass | 100 | 17 | 13.3 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/96a93f08-eebc-43a5-b413-5ecd4b6a148d) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `No Rust compiler in container`
- 5 min: `Node.js 18.19.1 lacks MockTimers.enable() needed by terminal-idle tests (Node 22+ required)`

Attempt 2:

- 5 min: `Node.js v18 MockTimers.enable() expects an Array argument, not { apis: [...] }`
- 2 min: `Node.js v18 MockTimers does not support 'Date' timer`
- 45 min: `Node.js v18 MockTimers corrupts timer system when clearTimeout() called on already-fired timer ID or undefined`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
