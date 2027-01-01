# shenyu

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/apache/shenyu, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/shenyu

## Pinned environment

- Project commit: `c8b8ccb801e0a47eb34dd52f30d33c0f7611d20c`
- Test commit: `c8b8ccb801e0a47eb34dd52f30d33c0f7611d20c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 11.3 to 59.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 33 | 32.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2ee14dc6-4ffa-471a-98a0-7a932352c92e) |
| 2 | fail | 20 | n/a | 11.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/668c0dd0-8bdf-4c56-af65-0cdc0abbaf68) |
| 3 | pass | 100 | 59 | 59.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/dc6432c4-ff15-4814-bb55-fee959130bff) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `Java 17 JDK not preinstalled in container`
- 3 min: `spring-boot-maven-plugin missing repackage goal in admin and bootstrap POMs`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
