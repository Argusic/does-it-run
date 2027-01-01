# hibernate-orm

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/hibernate/hibernate-orm, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/hibernate-orm

## Pinned environment

- Project commit: `e1f9fc665890067291278b67d3356b1e6754e554`
- Test commit: `e1f9fc665890067291278b67d3356b1e6754e554`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 23.7 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 22 | 24.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/e1751342-ca89-4ada-b1ce-2a8c605a3b8f) |
| 2 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9a048509-a9b7-4bfb-bd9c-ecfabe5aa363) |
| 3 | pass | 100 | 5.3 | 23.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/18e5249c-0f6e-4222-977d-442dd7c9bdde) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No JDK installed in container`
- 1 min: `unzip not available (no root access), blocking SDKMAN install`
- `Gradle daemon worker shutdown race at end of test run (Could not stop all services)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
