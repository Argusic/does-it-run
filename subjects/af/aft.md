# aft

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cortexkit/aft, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/aft

## Pinned environment

- Project commit: `17f2c807c9f5df1b55e40b4efce3bd54e3262ecc`
- Test commit: `17f2c807c9f5df1b55e40b4efce3bd54e3262ecc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 42.6 to 54.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 54.2 | 54.5 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/57627b41-fe19-4fc7-8cac-2ac37eb1b9be) |
| 2 | pass | 100 | 41 | 42.6 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/380d9f6b-7646-4713-8a12-7a59928549b3) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Missing rustc and cargo toolchain`
- 0.5 min: `Missing bun runtime`
- 4 min: `Missing unzip binary - 5 TypeScript tests failed`
- 2 min: `Rust lib tests: InsecureParentDirectory error in 24 gh_shim/subc tests`
- 8 min: `Rust lib tests: 3 agent_child_env hook tests failed (duplicate Co-authored-by trailers)`
- 1 min: `Pi plugin: read vision capability test used legacy gh_read config key`

Attempt 2:

- 1 min: `Rust toolchain not pre-installed (no rustc or cargo)`
- 1 min: `Bun not pre-installed`
- 1 min: `unzip not pre-installed (required by JS test suite for lsp-github-install tests)`
- `24 Rust test failures: agent_child_env::tests (3) due to git 2.43 interpret-trailers behavior differing from test expectations; subc::tests (2) and gh_shim::tests (19) due to subc-transport refusing group-writable /tmp directories (mode 077`
- `3 JS test failures in @cortexkit/aft-opencode: e2e bg notifications timing-dependent ordering issues`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
