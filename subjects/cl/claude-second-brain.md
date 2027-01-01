# claude-second-brain

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jessepinkman9900/claude-second-brain, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/claude-second-brain

## Pinned environment

- Project commit: `435103bc90f93c9c1da759294e75726d208201db`
- Test commit: `435103bc90f93c9c1da759294e75726d208201db`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.8 to 5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 2.8 | 4 | 4 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/fae73a94-8999-4779-b85f-15acd836b4de) |
| 2 | pass | 100 | 0.27 | 5 | 2 | 2 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/c8a0630a-ab51-4903-a791-dfc3d5577209) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 is too old; project requires >=22. @clack/core uses styleText from node:util which is Node 22+ only, breaking all tests that import bin/create.js`
- 0.5 min: `pnpm not found in PATH`
- 0.2 min: `npm install -g pnpm fails with EACCES (npm prefix is /usr/local, owned by root)`
- 0.3 min: `pnpm ignored build scripts for es5-ext, esbuild, vue-demi on first install`

Attempt 2:

- 0.08 min: `Node.js v18 installed, project requires >=22.0.0`
- 0.02 min: `pnpm not available in PATH`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
