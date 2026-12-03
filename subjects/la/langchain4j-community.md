# langchain4j-community

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/langchain4j/langchain4j-community, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/langchain4j-community

## Pinned environment

- Project commit: `40d53d17a5c5c33348225ddd95d5e6ba1718af3e`
- Test commit: `40d53d17a5c5c33348225ddd95d5e6ba1718af3e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 27.2 to 27.2 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 90 | 26 | 27.2 | 2 | 1 | [run](https://argusic.com/run/88959d42-0e08-4120-bd19-36d3347c2498) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No JDK or Maven in container (Java 17+ required)`
- `13 integration tests fail: need Docker (MySQL/Postgres/Neo4j via testcontainers) or external services (Xinference server)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
