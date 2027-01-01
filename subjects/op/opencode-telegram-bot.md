# opencode-telegram-bot

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/grinev/opencode-telegram-bot, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/opencode-telegram-bot

## Pinned environment

- Project commit: `fac8c99ed8213d8a669a4cb2c864e97e6a5c613b`
- Test commit: `fac8c99ed8213d8a669a4cb2c864e97e6a5c613b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 13.6 to 16.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 16.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5256c496-b260-4802-b9c1-31898c09c1e8) |
| 2 | pass with mocks | 92 | 8 | 13.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/b7f89b0b-4133-4a5b-bc72-4bde25be4d5c) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 is below the required ^22.14.0; npm install succeeded with EBADENGINE warnings but vitest failed at startup ('node:util' does not export 'styleText')`
- 5 min: `Container has /.dockerenv, making isContainerRuntime() return true in production code. Five test files (open, worktree, opencode-start, opencode-stop, auto-restart) did not mock isContainerRuntime, so commands returned 'not available in Doc`
- `4 e2e forward-proxy tests fail (socks, socks5, socks5h, http) trying to connect to IPv6 loopback ::1 , IPv6 loopback is not reachable in this container`

Attempt 2:

- 1 min: `Node.js 18 installed but project requires ^22.14.0`
- 5 min: `25 test failures across 5 files because /.dockerenv exists in this container, making isContainerRuntime() always return true`
- 2 min: `4 e2e proxy test failures because ::1 (IPv6 loopback) is unavailable in this container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
