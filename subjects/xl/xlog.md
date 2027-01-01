# xlog

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/emad-elsaid/xlog, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/xlog

## Pinned environment

- Project commit: `f0e4d8d20168413cdcf6339384831fd6660d3702`
- Test commit: `f0e4d8d20168413cdcf6339384831fd6660d3702`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 9.2 to 29.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 30 | 29.5 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/6817e7b3-f05d-4ad2-b9ab-b117c0837db4) |
| 2 | pass | 100 | 8 | 9.2 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/26b73f9c-1463-4671-82ef-ff95c8b7b474) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Go 1.26 compiler not found in container`
- 5 min: `Go std library source missing (golang-1.26-src package was a transitional stub)`

Attempt 2:

- 1 min: `Go not installed`
- 1 min: `TestCheckGPGConfiguration: gpg binary not in PATH on test 'gpg flag set and binary exists'`
- 1 min: `TestPageModTime: filesystem mtime clock skew in container caused test failure`
- 2 min: `TestRender_WithTodos/Page_without_todos: stale page AST cache across subtests`
- 3 min: `TestFindBrokenLinks: multiple subtests fail due to cached memoized page objects with stale mtime and one pre-existing folder test bug`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
