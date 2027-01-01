# askgit

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/patrickdevivo/askgit, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/askgit

## Pinned environment

- Project commit: `cd0d10e7fad9f946a16a435cfc7377ec8499dd03`
- Test commit: `cd0d10e7fad9f946a16a435cfc7377ec8499dd03`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 18.3 to 46.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 22 | 46.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/812115c7-ca66-4fef-a81c-2cf33998be0e) |
| 2 | pass | 100 | 19 | 18.3 | 2 | 2 | standard | reviewed on 2026-12-27 | [run](https://argusic.com/run/f3c3b6d7-515f-4fde-bdf7-3aaabd1782b8) |
| 3 | pass | 100 | 28 | 23.3 | 3 | 3 | standard | reviewed on 2026-12-28 | [run](https://argusic.com/run/3904f135-9692-48a2-82e3-e9e0ae494d50) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Git 2.43.0 does not support '--no-lazy-fetch' (introduced in Git 2.45). This caused all git operations to fail with 'unknown option: --no-lazy-fetch'`
- 15 min: `Test 'blame_porcelain_renames_no_trailing_lf_and_read_file_limits' fails on Git 2.43.0: 'git blame --porcelain' does not attribute lines to the original commit when a renamed file lacks a trailing newline. This is a Git version behavior dif`

Attempt 2:

- 5 min: `git 2.43.0 does not support --no-lazy-fetch flag (added in git 2.45), causing all git commands to fail with 'unknown option: --no-lazy-fetch'`
- 10 min: `blame_porcelain_renames_no_trailing_lf_and_read_file_limits test fails on git 2.43.0 because git blame cannot detect renames for files without trailing newlines`

Attempt 3:

- 1 min: `Rust toolchain not installed in container`
- 5 min: `git --no-lazy-fetch unsupported on Git 2.43.0 (requires 2.44+)`
- 3 min: `blame test expects git>=2.44 rename detection, Git 2.43.0 attributes all lines to rename commit`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
