# umldoclet

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/talsma-ict/umldoclet, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/umldoclet

## Pinned environment

- Project commit: `03d00eac9ac44ef7c03991dc995d7ce4f8d2e3a4`
- Test commit: `03d00eac9ac44ef7c03991dc995d7ce4f8d2e3a4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4 to 30.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 30 | 30.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/565738ae-b5c6-4215-a5f1-5b8c2968ad1d) |
| 2 | pass | 100 | 3 | 4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/b2b012f0-ae3f-4744-8c88-a70118b94c1d) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `No JDK or Maven installed in container (Ubuntu 24.04, no root access)`
- 5 min: `Docker unavailable: RemotePlantumlGeneratorTest uses testcontainers with @Container annotation`

Attempt 2:

- 1 min: `No JDK installed in container`
- 1 min: `RemotePlantumlGeneratorTest failed: Docker unavailable for Testcontainers`
- 1 min: `PlantUML TikzFontDistortion ClassNotFoundException with default shaded jar`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
