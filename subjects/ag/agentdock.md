# agentdock

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/uvwt/agentdock, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/agentdock

## Pinned environment

- Project commit: `81ef14e7dec29e21b60898c85363a88ecc406d2b`
- Test commit: `81ef14e7dec29e21b60898c85363a88ecc406d2b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.3 to 8.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 2.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/aed8aaa8-9be7-4e2a-8c13-005e4b7bdf77) |
| 2 | pass | 100 | 12 | 8.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/eecdc9fe-f0f7-41e6-9a6c-212fdd4d653e) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Go 1.26.5 was not installed in the container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
