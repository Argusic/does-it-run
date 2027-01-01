# shardingsphere-elasticjob

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/apache/shardingsphere-elasticjob, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/shardingsphere-elasticjob

## Pinned environment

- Project commit: `2a747ab788f9ff0c1cde0d123cd7206bba480531`
- Test commit: `2a747ab788f9ff0c1cde0d123cd7206bba480531`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 13.5 to 26 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 19.6 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/5a47addd-bab6-45f4-84d1-e564b300d22b) |
| 2 | pass | 100 | 12 | 26 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/b5b0d179-a780-440f-87db-002ea21bb505) |
| 3 | pass | 100 | 13 | 13.5 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/fb2f8b3a-1b74-4779-beec-57d6493c6a22) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No JDK installed in container - Java 8+ required`
- 1 min: `No ZooKeeper installed - ZooKeeper 3.6+ required`
- 1 min: `JDK 11 rejected by maven-enforcer-plugin - requires JDK 17+`

Attempt 2:

- 8 min: `No Java JDK installed on the system`
- 4 min: `No Maven installed on the system`

Attempt 3:

- 2 min: `No Java JDK installed in container`
- 1 min: `No Maven installed in container`
- 3 min: `Initial JDK 11 download was insufficient (project requires JDK 17+)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
