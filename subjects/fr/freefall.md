# freefall

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/walidboulanouar/freefall, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/freefall

## Pinned environment

- Project commit: `b015caacb838178b6cb7855e0b2e413e052725a5`
- Test commit: `b015caacb838178b6cb7855e0b2e413e052725a5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services, no run possible
- Valid runs: 3; wall time 46.1 to 51.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.2 | 51.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e2190eb6-bfbc-4810-a4b8-bff935fbd6f9) |
| 2 | pass with mocks | 92 | 0.17 | 46.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/26e56f8c-8854-4608-89bf-6f18967a0624) |
| 3 | fail | 20 | n/a | 47 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/68518822-cbaa-4cc3-890c-8d6d30191075) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Trusted group IDs (_TRUSTED_GIDS) hardcoded to macOS values {0, 80}, causing directory ownership checks to fail on Linux because the tmp dir's group-write bit (0o020) was set and the group was not in the trusted set. This made find_codex()`

Attempt 2:

- 0.5 min: `27 test failures on Linux: _safe_owner() rejects group-writable directories when the group is not in the hardcoded macOS-specific set {0, 80}. The Linux container uses umask 0002 so mkdir(parents=True) creates dirs with mode 0775, and the r`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
