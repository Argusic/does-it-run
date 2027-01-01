# dsh-deepseek-web-login

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cv-superding/dsh-deepseek-web-login, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/dsh-deepseek-web-login

## Pinned environment

- Project commit: `b830d0501214e7c19a42cefa6bf5827ac92e559a`
- Test commit: `b830d0501214e7c19a42cefa6bf5827ac92e559a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 4.6 to 5.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 4.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1c43eed1-ab55-4471-a4fa-1e952148722d) |
| 2 | pass with mocks | 92 | 1 | 5.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/1e966c91-7c7a-40c0-a393-222259d0e97d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `System Node.js v18.19.1 does not meet project requirement ^22.18.0 || >=24.11.0 , TypeScript files would not load via ESM`

Attempt 2:

- 3 min: `tests/check-ui-copy.mjs: import.meta.dirname is Node 22+ only, crashes on Node 18`
- 1 min: `node scripts/build.mjs fails: rolldown requires Node >=20 (have 18)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
