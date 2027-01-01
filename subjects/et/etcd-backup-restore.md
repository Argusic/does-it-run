# etcd-backup-restore

**Verdict: runs.** Argusic Score 95 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gardener/etcd-backup-restore, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/etcd-backup-restore

## Pinned environment

- Project commit: `e51fbc84b564702af7a71f24ef2d0d087472e6c4`
- Test commit: `e51fbc84b564702af7a71f24ef2d0d087472e6c4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 25.5 to 41.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 41 | 41.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e4e4b57d-9fcf-4e68-a8b9-dce6cd001bb9) |
| 2 | pass | 90 | 23 | 25.5 | 4 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/5f9bf2be-ec48-4ca2-92b8-25535b9be6d6) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `Go compiler not found in container (no root, no pre-installed go)`
- 2 min: `pkg/member/member_control_suite_test.go resolved ../../../test/output outside repo (/work/test/) which does not exist; permission denied on mkdir`

Attempt 2:

- 3 min: `Go not installed in container; had to install go1.26.11 manually`
- 6 min: `pkg/defragmentor test times out (known flaky test per test-unit.sh)`
- 2 min: `pkg/initializer/validator test panics writing snap to missing directory`
- 1 min: `pkg/miscellaneous test flaky due to leftover ~/default.bkp from prior runs`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
