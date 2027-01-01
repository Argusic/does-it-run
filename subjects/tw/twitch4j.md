# twitch4j

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/twitch4j/twitch4j, licensed MIT, written in Java.

Evidence and recordings: https://argusic.com/subject/twitch4j

## Pinned environment

- Project commit: `0c3d952f23ab27f4c96b05bb2b651649698eea63`
- Test commit: `0c3d952f23ab27f4c96b05bb2b651649698eea63`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 5.5 to 10.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 10.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/75513eaa-1043-4c82-976d-aa3ab3dd9816) |
| 2 | pass with mocks | 92 | 5 | 5.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/dd7e5599-be49-428a-8779-c94a010956d4) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No JDK or Java runtime found in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
