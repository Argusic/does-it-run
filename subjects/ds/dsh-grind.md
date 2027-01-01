# dsh-Grind

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/SenmuuuuW/dsh-Grind, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dsh-grind

## Pinned environment

- Project commit: `28b0a06ca70c7a9950fbcc80a345065e8170e104`
- Test commit: `28b0a06ca70c7a9950fbcc80a345065e8170e104`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 10.4 to 11.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 11 | 11.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/5d259790-1c40-4abd-83c9-684ebdb8953f) |
| 2 | pass with mocks | 92 | 10 | 10.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/56141cb8-5ec4-4e16-9fdf-3d68baec3548) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 too old (project requires ^22.19.0 || >=24.0.0)`
- 1 min: `pnpm not available for new Node version`
- 1 min: `rolldown native binding missing after Node upgrade`
- 1 min: `pnpm build script approvals required`

Attempt 2:

- 2 min: `Node.js v18.19.1 too old, project requires ^22.19.0 or >=24.0.0`
- 1 min: `pnpm not found in PATH`
- 1 min: `rolldown native binding @rolldown/binding-linux-x64-gnu missing after install with Node 18`
- 1 min: `Old node_modules_old directory caused 6 failing zod test suites (missing optional deps)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
