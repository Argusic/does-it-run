# restic-automatic-backup-scheduler

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/erikw/restic-automatic-backup-scheduler, licensed BSD-3-Clause, written in Shell.

Evidence and recordings: https://argusic.com/subject/restic-automatic-backup-scheduler

## Pinned environment

- Project commit: `4663e87ecbb82f0eb70da914b408d896ac7ec3ba`
- Test commit: `4663e87ecbb82f0eb70da914b408d896ac7ec3ba`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.3 to 4.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 4.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/78501951-d240-4132-b69b-7d99473c6781) |
| 2 | pass | 100 | 3.5 | 4.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/3ce1b97e-791c-422a-90ed-a8df4eeddb47) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `restic binary not found in container; installed separately`
- 0.3 min: `B2_ARG initialized as empty string causing spurious empty argument to restic check when B2_CONNECTIONS unset`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
