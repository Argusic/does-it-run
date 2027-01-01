# FastCopy

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/x8699876/FastCopy, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/fastcopy

## Pinned environment

- Project commit: `e598c7c8b0b5c982c9301300069a3e7316a2c5fa`
- Test commit: `e598c7c8b0b5c982c9301300069a3e7316a2c5fa`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6 to 6.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 19 | 6.4 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/190a54c3-ddfa-4575-af8e-da2c6fbcb4a7) |
| 2 | pass | 100 | 6 | 6 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/cee31f62-1a1a-4cf5-b214-4930f9930b2f) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Java, Maven, Ant not installed in container`
- 1 min: `Maven compiler plugin disabled (phase=none) for IntelliJ-only workflow`
- 1 min: `ideauidesigner-maven-plugin (1.0-beta-2) not available on Maven Central`
- 1 min: `validate step required pre-compiled classes from IntelliJ`
- 1 min: `fastcopy-ui profile activeByDefault with unresolved JetBrains dependencies`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
