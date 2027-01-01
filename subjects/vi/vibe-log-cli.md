# vibe-log-cli

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vibe-log/vibe-log-cli, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/vibe-log-cli

## Pinned environment

- Project commit: `0354df12d7747d24023d71a996f6e6a011500843`
- Test commit: `0354df12d7747d24023d71a996f6e6a011500843`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 9.7 to 23.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1 | 23.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/7d01ced7-e90e-4924-83c3-68610f9a9405) |
| 2 | pass | 100 | 9 | 9.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/7141fe48-9142-4d58-a0ed-3ba2249f3a26) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `vitest 3.x requires Node 20+ (container has Node 18.19.1)`
- 10 min: `3 test files with 8 test failures due to mock lifecycle and module reload issues`
- 5 min: `@agentclientprotocol/sdk is ESM-only but tsup emitted CJS, causing ERR_REQUIRE_ESM at runtime`

Attempt 2:

- 2 min: `Vite 7 (via vitest 3.2.4) dropped Node 18 support causing ERR_REQUIRE_ESM startup error`
- 3 min: `vi.resetAllMocks() in cleanupTestEnv() destroys vi.fn() implementations used by config test's mock Conf module, causing 'Invalid API URL: undefined'`
- 1 min: `hook-utils test 'should return last N lines' used readHooksLog(5) but each log entry is multi-line, so 'Error 3' wasn't within the last 5 lines`
- 2 min: `vitest auto-mock of auth/token (which has re-exports from config) lost mock implementations after vi.clearAllMocks(), and vi.mock for non-existent push-up-sync module in nested beforeEach corrupted mock registry`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
