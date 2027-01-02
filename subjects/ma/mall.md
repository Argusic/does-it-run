# mall

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/macrozheng/mall, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/mall

## Pinned environment

- Project commit: `dcaa93b3150352e5044708d7211b5bed0af4509f`
- Test commit: `dcaa93b3150352e5044708d7211b5bed0af4509f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 17 to 17 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 17 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/972fd6dd-80ca-404c-aed4-fd05d9521c38) |

## What was observed on a clean machine

Attempt 1:

- 14 min: `Mall-admin fails at startup with default config because MySQL and Redis are not running; also Druid initial-size:5 causes eager connection failure`
- `Mall-search module tests fail - require Elasticsearch server not available in this environment`
- `PortalProductDaoTests and PmsDaoTests use actual DAO methods requiring MySQL tables with data`
- 2 min: `Java 17 JDK and Maven not pre-installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
