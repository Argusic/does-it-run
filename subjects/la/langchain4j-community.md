# langchain4j-community

**Verdict: runs.** Argusic Score 91 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/langchain4j/langchain4j-community, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/langchain4j-community

## Pinned environment

- Project commit: `40d53d17a5c5c33348225ddd95d5e6ba1718af3e`
- Test commit: `40d53d17a5c5c33348225ddd95d5e6ba1718af3e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 27.2 to 30.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 90 | 26 | 27.2 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/88959d42-0e08-4120-bd19-36d3347c2498) |
| 2 | pass with mocks | 92 | 30 | 30.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ca5dc511-24fa-4d5c-aa79-86b77544187e) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No JDK or Maven in container (Java 17+ required)`
- `13 integration tests fail: need Docker (MySQL/Postgres/Neo4j via testcontainers) or external services (Xinference server)`

Attempt 2:

- 2 min: `Java runtime not found in container. No JDK was pre-installed.`
- 1 min: `Neo4j modules (embedding-store and content-retriever) require Docker, which is not available in the container.`
- 1 min: `Vearch Spring Boot 4 starter has pre-existing Maven enforcer dependency version conflicts (RequireUpperBoundDeps).`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
