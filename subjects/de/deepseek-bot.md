# DeepSeek-Bot

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Fei2411/DeepSeek-Bot, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/deepseek-bot

## Pinned environment

- Project commit: `1bebe826f74e9a72cabafd3b80602b05af867b38`
- Test commit: `1bebe826f74e9a72cabafd3b80602b05af867b38`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 4.8 to 5.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3.4 | 5.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/8d7b0b5c-7641-4f8c-8a2a-35204605a1ba) |
| 2 | pass with mocks | 92 | 15 | 5.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/76498de9-33b2-468e-9edd-6707542f5388) |
| 3 | pass with mocks | 92 | 3.5 | 4.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/5e6763df-a513-4521-a29f-acb86f6a0dc2) |

## What was observed on a clean machine

Attempt 1:

- 0.4 min: `Node.js v18 is too old; project requires Node 22+ for 'registerHooks' from 'node:module'`
- 0.5 min: `oxlint native binding @oxlint/binding-linux-x64-gnu not installed by 'npm run harness' on Node 18`
- `Desktop app (Electron) prints DBus errors in container without system bus`

Attempt 2:

- 5 min: `Node.js v18 lacks node:module registerHooks (needs v22+)`
- 2 min: `oxlint native binary binding-linux-x64-gnu not installed by npm run harness (optional dependency issue)`

Attempt 3:

- 0.2 min: `Node.js 18.19.1 (system package) lacks 'registerHooks' from 'node:module', required by test harness-resolve.mjs`
- 0.1 min: `oxlint optional native binding @oxlint/binding-linux-x64-gnu not installed by npm run harness (--no-package-lock skips optional deps)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
