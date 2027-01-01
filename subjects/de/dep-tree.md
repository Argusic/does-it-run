# dep-tree

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gabotechs/dep-tree, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/dep-tree

## Pinned environment

- Project commit: `341a08f7ab1e0f2e1aa615d190d05878c7ac9027`
- Test commit: `341a08f7ab1e0f2e1aa615d190d05878c7ac9027`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.2 to 7.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 25 | 6.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/28bbbbc5-084c-4ded-a510-f2877c4eadec) |
| 2 | pass | 100 | 5 | 7.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/747dce23-259d-4e54-9471-806a377951ef) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Test TestRoot/tree_.root_test/main.py_--json_--exclude_.root_test/*.py failed: path-dependent threshold JustExpectAtLeast:90 was too high for the workspace path length (75 chars vs 90 required)`
- 4 min: `Test TestFilesFromArgs/Double_globstar_expansion_(3) failed: path ../../dep-tree/inte*/**/grammar_test.go assumes repo at /work/dep-tree/ but it's at /work/repo/`
- 4 min: `Test TestFilesFromArgs/Double_globstar_expansion_(4) failed: path /work/dep-tree/internal/... assumes repo at /work/dep-tree/`
- 3 min: `Go binary not found in container - needed to install Go toolchain`
- 1 min: `Web npm dependencies not installed`

Attempt 2:

- 1 min: `Go not installed in container`
- 1 min: `Golden tests had hardcoded absolute paths from original developer's machine (/Users/gabriel/dep-tree/...)`
- 1 min: `Double_globstar_expansion tests (3) and (4) assumed repo parent directory is named 'dep-tree', but container path is /work/repo`
- `Backup file root_test.go.bak caused Single_globstar_should_not_include_dirs test to fail (expected 7 files, got 8)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
