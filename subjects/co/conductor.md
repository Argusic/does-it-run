# conductor

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/conductor-oss/conductor, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/conductor

## Pinned environment

- Project commit: `da325130588fdff8ed89f924d77a970ca63bcdf1`
- Test commit: `da325130588fdff8ed89f924d77a970ca63bcdf1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 13.4 to 21.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 28 | 13.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/ef0e7464-de0c-4f50-9c19-64b68ffa8221) |
| 2 | pass | 100 | 18 | 18.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f45fec83-c918-4259-bc3c-249a9c597823) |
| 3 | pass | 90 | 21 | 21.9 | 4 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8c3adab2-9987-45e4-8ed5-316d83b7e7e9) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Java 21 not installed in container. No package manager access (no root).`
- 1 min: `npm install -g failed: EACCES writing to /usr/local/lib/node_modules (no root).`
- 1 min: `conductor workflow create failed: no server configured (CONDUCTOR_SERVER_URL not set by conductor server start).`
- 3 min: `2 failing tests in conductor-ai module: MongoVectorDBTest and JDBCEndToEndTest require Docker, which is unavailable in this container.`

Attempt 2:

- 1 min: `Java 21 not pre-installed on system`
- `Docker not available - 7 Testcontainers tests fail across 4 modules (conductor-ai, conductor-http-task, conductor-kafka, conductor-workflow-event-listener)`

Attempt 3:

- 3 min: `Java 21+ not installed in container`
- `Docker unavailable , 8 Testcontainers tests fail across conductor-ai, conductor-cassandra-persistence, conductor-kafka, and conductor-redis-lock modules`
- 5 min: `ElasticSearch RestClient health check causes server health to report DOWN`
- `UI (ui-next) build fails , Vite 7.x requires Node.js 20.19+/22.12+, container has Node 18.19.1; also runs out of memory`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
