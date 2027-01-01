# axios

**Verdict: runs.** Argusic Score 92.9 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/axios/axios, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/axios

## Pinned environment

- Project commit: `961241f6c19798eff16b0869486c125430a17961`
- Test commit: `961241f6c19798eff16b0869486c125430a17961`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 6.3 to 7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 6.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/9bf16b93-2981-4c05-8bc7-d6a417d53c36) |
| 2 | pass with mocks | 92 | 0.5 | 7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e6fcbca8-69a4-4136-b8da-9603839c9e9c) |
| 3 | pass | 86.67 | 5 | 6.9 | 3 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/6004f70f-e708-4f4c-b9a5-bdb12d5c79a1) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18 too old for vitest/rolldown (requires node:util.styleText, native bindings)`
- 1 min: `Missing @rolldown/binding-linux-x64-gnu native binding (ignore-scripts=true prevents optional dep install)`

Attempt 2:

- 5 min: `vitest 4.x test runner requires Node >=20 for its vite/rolldown dependencies (uses node:util.styleText and node:util.parseEnv which don't exist in Node 18)`

Attempt 3:

- 3 min: `Node 18.19.1 too old for vitest 4.x/rolldown 1.x test toolchain`
- `IPv6 test failure: connect EADDRNOTAVAIL ::1:8020`
- `Fetch header-ordering test failure: authorization header mutated by prior test`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
