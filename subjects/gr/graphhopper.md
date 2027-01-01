# graphhopper

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/graphhopper/graphhopper, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/graphhopper

## Pinned environment

- Project commit: `c1a6369ee4edc87626b41a4d842ed0373af1ce66`
- Test commit: `c1a6369ee4edc87626b41a4d842ed0373af1ce66`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 12.9 to 37.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 37 | 37.1 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0bc6cf38-cdf2-42c7-a9e4-01d93c7a990a) |
| 2 | pass | 100 | 8 | 12.9 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/7193cb33-ae04-4a0b-807c-204905312b16) |
| 3 | pass | 100 | 12 | 19.9 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2d732ce7-a600-47a5-b6c0-7124b5a4ee85) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `No JDK installed, project targets Java 25`
- 1 min: `No Maven installed`
- 2 min: `Initial JDK 21 doesn't support targeting release 25`

Attempt 3:

- 3 min: `Java/Maven not installed, required JDK 25 and Maven 3`
- 2 min: `Config error: server section used 'application_connectors' but Dropwizard config expects correct format`
- 1 min: `Missing 'import.osm.ignored_highways' config property`
- 2 min: `Encoded value errors: 'ferry_speed' then 'road_environment' were missing`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
