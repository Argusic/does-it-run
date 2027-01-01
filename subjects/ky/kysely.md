# kysely

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kysely-org/kysely, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/kysely

## Pinned environment

- Project commit: `cd479e295aaf13eb9e2140efdae7e57d6b2e412e`
- Test commit: `cd479e295aaf13eb9e2140efdae7e57d6b2e412e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible, run with mocked services
- Valid runs: 3; wall time 6.9 to 23.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 6.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/fabf55f1-58fb-4232-a7ae-94a9339f3aba) |
| 2 | fail | 20 | n/a | 9.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c8de5b3e-4805-4a12-81f9-f4a9df2e1240) |
| 3 | pass with mocks | 92 | 2 | 23.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/6acca8a4-873b-4f62-b82d-d0a6afc363c0) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18 was installed but project requires >=22`
- 1 min: `pnpm not found in PATH before nvm switch`

Attempt 3:

- 15 min: `better-sqlite3 v13.0.3/13.2.0 prebuilt native addon (linux-x64.node) segfaults on load; compiled from source also crashes with 'Error::New napi_get_last_error_info' during napi_register_module_v1. Root cause: binding.gyp sets NAPI_VERSION=1`
- `2 test failures in FileMigrationProvider: ERR_UNKNOWN_FILE_EXTENSION for .ts and .mts migration test files - Node.js ESM loader does not natively recognize these extensions.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
