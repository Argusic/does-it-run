# Janus

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/janus-sh/Janus, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/janus

## Pinned environment

- Project commit: `d986b349ea73e48a93cf7b905e48a678e2dc674e`
- Test commit: `d986b349ea73e48a93cf7b905e48a678e2dc674e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 1.1 to 1.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 1.4 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a143ae58-0968-49d8-9615-42f3f6a6a82e) |
| 2 | pass with mocks | 92 | 0.4 | 1.1 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c2cb765b-bd55-44c9-a1e9-d2e8b49d4570) |
| 3 | pass | 100 | 4 | 1.1 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/33517021-3d67-4073-8036-b0e3f0c28d9a) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 in container, project requires >=22.19.0`

Attempt 2:

- 0.3 min: `Container Node.js is v18.19.1, project requires >=22.19.0`

Attempt 3:

- 1 min: `Bundled Node.js v18.19.1 does not satisfy engine requirement >=22.19.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
