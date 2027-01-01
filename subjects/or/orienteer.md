# Orienteer

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/OrienteerBAP/Orienteer, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/orienteer

## Pinned environment

- Project commit: `f84617f9606bc64d7f24ffb5ee8b8848aeb8c225`
- Test commit: `f84617f9606bc64d7f24ffb5ee8b8848aeb8c225`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.8 to 14.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 13.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/b2127bdd-27e7-4384-a507-61636caaf9f3) |
| 2 | pass | 100 | 15 | 14.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/f78abc77-d719-46d5-b2f8-b43723ca32bb) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No JDK installed in container`
- 1 min: `JDK has dangling symlinks to /etc/java-21-openjdk/ that don't exist`
- 2 min: `JDK CA truststore empty causing trustAnchors parameter must be non-empty`

Attempt 2:

- 3 min: `No Java runtime available in the container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
