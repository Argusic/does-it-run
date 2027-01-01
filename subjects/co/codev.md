# codev

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cluesmith/codev, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/codev

## Pinned environment

- Project commit: `1caf6ce92f3b1f493eb1cbe8cad5b7e0d8661dc0`
- Test commit: `1caf6ce92f3b1f493eb1cbe8cad5b7e0d8661dc0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.1 to 45.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 13.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/14a98d48-b062-4317-9ff3-030053c913c3) |
| 2 | pass | 100 | 27 | 45.6 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/5331050e-639f-49a2-8a2a-142fe90d12c0) |

## What was observed on a clean machine

Attempt 1:

- `pnpm not on PATH and required for install`
- 1 min: `Node.js v18 but project requires >=20; rolldown uses node:util.styleText unavailable in 18`
- 2 min: `3 test files timing out in constrained container (session-manager, spec-755-migration, tower-cloud-cli)`

Attempt 2:

- 8 min: `Node.js v18.19.1 is below the required v20 , better-sqlite3 native addon built for wrong ABI (108 vs 109)`
- 3 min: `@cluesmith/codev-artifact-canvas build fails on Node 18 , rolldown requires node:util.styleText (Node 21+)`
- 1 min: `vitest 4 migration: poolOptions.forks was removed, causing a deprecation warning`
- 5 min: `vitest 4 strict defaults cause 156 timer-dependent tests to fail with hook/test timeouts`
- `17 test files fail (156 tests) , all hook/test timeouts in fake-timer-dependent suites (tower-websocket, tunnel-client, bench, pty-session-delivery, etc.)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
