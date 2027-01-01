# enrichable

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/context-dot-dev/enrichable, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/enrichable

## Pinned environment

- Project commit: `640e58ee2eecf525b3378386180da180c869e985`
- Test commit: `640e58ee2eecf525b3378386180da180c869e985`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 5.6 to 8.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 10 | 5.6 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/52864aee-d4d3-4fbb-bc3d-d84399afa92f) |
| 2 | pass | 100 | 2.5 | 8.1 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/207ca04f-4249-44c8-9d6b-9143e6980991) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Node.js version 18.19.1 did not satisfy .nvmrc requirement of 22.23.4, causing unmet dependency warnings for playwright, undici, and eslint`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
