# DSH-better-sidebar

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/omdsh-dev/DSH-better-sidebar, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dsh-better-sidebar

## Pinned environment

- Project commit: `1499502bfa63c8724070eef10dba5fa15b659a97`
- Test commit: `1499502bfa63c8724070eef10dba5fa15b659a97`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services, real run
- Valid runs: 3; wall time 22.1 to 77.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 40.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f09405f0-1f4a-4946-9c10-cb4314fbadd6) |
| 2 | pass with mocks | 92 | 25 | 77.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/c3d11dc0-61bd-44db-a544-a4ae1acae00a) |
| 3 | pass | 100 | 3 | 22.1 | 5 | 5 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/617a3d8c-506f-4e09-86f1-bf9c02f8c1a7) |

## What was observed on a clean machine

Attempt 2:

- 5 min: `Node.js v18 did not satisfy pnpm 11 requirement (>=22.13); pnpm 9 used instead then Node upgraded via 'n' to v22`
- 1 min: `git identity not configured, causing revert/cherry-pick tests to fail`
- 2 min: `Japanese locale file missing pluginMnemeName and pluginMnemeDesc keys, key-set equality test failed`
- 5 min: `All 18 non-zh locale files missing 6 keys each (pluginAgentPersonaName, pluginAgentPersonaDesc, pluginTylinaName, pluginTylinaDesc, pluginMnemeName, pluginMnemeDesc)`
- `market-manifest pack test very slow (288s) and plugin-meta pack test also slow; E2E tests need real DSH host`

Attempt 3:

- 3 min: `Node.js v18 too old (requires >=20), pnpm not installed`
- 5 min: `Locale test: 18 locale files missing keys compared to zh dictionary`
- 1 min: `Git log test: shallow clone has only 1 commit, test expects 5`
- 1 min: `Git identity test: git user.email/name not configured`
- 1 min: `E2E mount: pnpm 11 requires CI=true for non-TTY`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
