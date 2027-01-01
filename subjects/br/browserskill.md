# BrowserSkill

**Verdict: runs.** Argusic Score 92.9 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Tencent/BrowserSkill, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/browserskill

## Pinned environment

- Project commit: `f62e283cbb848118096491d1926d8714ebf05b8f`
- Test commit: `f62e283cbb848118096491d1926d8714ebf05b8f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 11.2 to 34.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 17.1 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/f51d542e-eb9f-4be1-b73a-3b4a97c81ec0) |
| 2 | pass with mocks | 78.67 | 33 | 34.1 | 3 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bf12eb1a-47bb-4211-b274-09546381e48d) |
| 3 | pass | 100 | 11 | 11.2 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/98444ed1-ffe7-4a40-a4e0-b913d469a2f4) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js 18 (v18.19.1) lacks 'styleText' in 'node:util', which rolldown/vitest dependency requires`
- 1 min: `rolldown native bindings built for Node 18 were incompatible after switching to Node 22`
- 1 min: `vitest could not find '.wxt/tsconfig.json' needed by vite:oxc plugin`

Attempt 2:

- 15 min: `detach_smoke tests fail: daemon child fails to become ready within 3-second spawn deadline (container scheduling latency), and wait_for_pid_exit with 5-second timeout also fails because child process does not disappear fast enough after sto`
- 15 min: `status_cmd bsk_status_json_returns_structured_payload fails without BSK_AUTO_UPDATE=off: the daemon auto-updates itself from network (0.3.1 -> 0.5.0), replacing the source-built binary and changing protocol_version from 1.3 to 1.9`
- 5 min: `per_session_queue::dispatch_returns_session_not_found_for_unknown_session test hangs indefinitely in this container`

Attempt 3:

- 2 min: `No Rust toolchain installed`
- 1 min: `pnpm not installed; global npm install failed (EACCES)`
- 1 min: `Node v18 too old for vitest/rolldown (needs Node 21+)`
- 1 min: `@rolldown/binding-linux-x64-gnu optional dep missing`
- 1 min: `.wxt/tsconfig.json missing for vitest setup`
- `foreground_daemon_starts_and_stops Rust test timed out at 5s`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
