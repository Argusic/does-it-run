# syncope

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/apache/syncope, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/syncope

## Pinned environment

- Project commit: `ff7de522d3c5f15ac3bcb01f78f7567213592f8a`
- Test commit: `ff7de522d3c5f15ac3bcb01f78f7567213592f8a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 23.6 to 27.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 23 | 23.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1b434cea-3dbd-433f-a0ab-4492587472d3) |
| 2 | pass | 100 | 25.3 | 27.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2dbad7da-c9d9-4bd8-ad00-5ee63fe6835a) |

## What was observed on a clean machine

Attempt 2:

- 3.5 min: `No JDK or Maven installed in container`
- 1.5 min: `JDK 21 was not compatible with project (requires JDK >= 25)`
- 1 min: `Integration tests in fit/ modules require running Tomcat and external services (database, LDAP, Kafka)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
