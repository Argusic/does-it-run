# dopbase

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dophq/dopbase, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dopbase

## Pinned environment

- Project commit: `d61750521513b22584925ce3369f27e7a391cbb8`
- Test commit: `d61750521513b22584925ce3369f27e7a391cbb8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 12.3 to 12.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 12.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fc369513-2f5e-41e7-8fc8-955fb5033c4c) |
| 2 | pass | 100 | 11 | 12.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/3240598e-4854-4727-86a5-268159bc8ac1) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Rust toolchain not installed`
- 2 min: `Bun runtime not installed`
- 2 min: `Node.js v18 lacks styleText export from node:util, blocking UI build`
- 5 min: `secret_editor tests fail with 'editor session parent must be owned by you and not writable by other users' due to umask 002 making TempDir directories group-writable (0775)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
