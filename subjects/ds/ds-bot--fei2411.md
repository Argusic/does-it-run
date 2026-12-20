# DS-Bot

**Verdict: runs.** Argusic Score 95.1 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Fei2411/DS-Bot, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/run/cb5a365b-e34d-4f8b-b7ab-a7c6075bcdd5

## Pinned environment

- Project commit: `de55888a93983fc51c94f7d22bc94b4f8293205d`
- Test commit: `de55888a93983fc51c94f7d22bc94b4f8293205d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 5.5 to 51.7 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 85.33 | 3 | 5.5 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/cb5a365b-e34d-4f8b-b7ab-a7c6075bcdd5) |
| 2 | pass | 100 | 45 | 51.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/748ce473-617e-4e7a-bf22-f30413087d35) |
| 3 | pass | 100 | 12 | 12.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/da216cd7-f32d-4bb4-9466-449804df648b) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 installed but project requires v22.19+`
- `app/package-lock.json out of sync (missing ws@8.22.0), npm ci failed`
- `App test fails: ws@8.22.0 is a peer dependency not listed in 'dependencies'`

Attempt 2:

- 5 min: `Electron cannot start under SUID sandbox as non-root`

Attempt 3:

- 2 min: `Node.js 18 on system but project requires Node 22+. 'registerHooks' from node:module missing and native addons fail to build.`
- 2 min: `oxlint native binary (oxlint.linux-x64-gnu.node) missing after npm install with Node 18. Optional dep @oxlint/binding-linux-x64-gnu not installed.`
- 6 min: `app/package.test.mjs: lockfile regenerated with npm 10 has ws@8.23.4 marked peer+optional in lockfile v3 format, causing false-positive test failure.`
- 6 min: `app/test/session-check.test.mjs: native addon node-addon-require-builtin-linux-x64-gnu missing from initial Node 18 npm install; DSH boot fails.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
