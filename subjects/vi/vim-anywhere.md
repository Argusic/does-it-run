# vim-anywhere

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cknadler/vim-anywhere, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/vim-anywhere

## Pinned environment

- Project commit: `724bcc4f8f8419ce1f2a929ec2420730d491228a`
- Test commit: `724bcc4f8f8419ce1f2a929ec2420730d491228a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 2.1 to 33.8 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1.5 | 33.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e41c649f-6c75-40e7-add2-8aa3839616b8) |
| 2 | pass with mocks | 92 | 0.5 | 2.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/6778834c-4b7c-4d2d-89c4-880538730c7b) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `First run of test/run.bats had 4 failures due to stale npx cache state`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
