# agent-orchestrator

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/OrchestratorInc/agent-orchestrator, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/agent-orchestrator

## Pinned environment

- Project commit: `a922dd0cfb140b7640e3d1a55585992c53e63ffe`
- Test commit: `a922dd0cfb140b7640e3d1a55585992c53e63ffe`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 0.2 to 73.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 0.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3f0abe4b-a401-489e-a700-80e1dfdd64a8) |
| 2 | fail | 20 | n/a | 0.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fae35a9f-94ee-43b1-993b-be5301fbdc1f) |
| 3 | pass | 100 | 3.5 | 73.4 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/8f74191d-5506-4af7-9502-a550b43d2f36) |

## What was observed on a clean machine

Attempt 3:

- 10 min: `TestCrushLocalAuthStatusDoesNotUseProviderCatalog failed: OPENROUTER_API_KEY was not cleared by the test`
- 15 min: `codex_secure_file_unix_test.go and codex_accounts_test.go failures: Go 1.27 t.TempDir() creates numbered subdirectories with umask-dependent permissions (0775 vs 0700)`
- 2 min: `TestPrivateFileWriteCleansEmptyRemovalMarker failed: tombstone file created with wrong mode`
- 1 min: `TestPrivateFileRemovalReportsCommittedAfterDirectorySyncFailure failed: used errors.Is instead of codexFileMutationCommitted`
- 1 min: `TestPrivateFileReadRejectsUnsafeModeHardLinkAndOwner hardlink subtest failed: file was removed before test`
- 2 min: `npm run lint fails: golangci-lint v2.13.2 not yet compatible with Go 1.27.5 export data format`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
