# nvm

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nvm-sh/nvm, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/nvm

## Pinned environment

- Project commit: `50903c9d851ba82e1881084605667209362f3f1e`
- Test commit: `50903c9d851ba82e1881084605667209362f3f1e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 24.6 to 24.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 24.6 | 5 | 5 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/6d145107-5c9a-4008-915f-d3865b25f4d4) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `test/fixtures/nvmrc git submodule not checked out`
- `zsh not installed, 1 test requires it`
- `sudo not available, 2 tests require root`
- `command which node returns script output instead of path with mock node in PATH`
- `nvm_print_versions color format mismatch after nvm use system`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
