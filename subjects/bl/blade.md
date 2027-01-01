# blade

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/bladejava/blade, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/blade

## Pinned environment

- Project commit: `9033e0fd7d974def6cd9d76cc497e381b7cc465d`
- Test commit: `9033e0fd7d974def6cd9d76cc497e381b7cc465d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 29.9 to 48.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 47 | 48.4 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/dea09f5c-6deb-45a2-ad92-361200ef5e7f) |
| 2 | pass | 100 | 45 | 44.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/1b5f96b2-9542-4d4e-87d6-6b5b2cfff1ff) |
| 3 | pass | 100 | 29 | 29.9 | 6 | 6 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/70e3a529-403c-4d4f-8524-db04dc9a31de) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Missing JDK 27 - Java runtime not found in environment`
- 1 min: `Missing Node 24+ - Node v18 found, needs 24+`
- 3 min: `Missing PostgreSQL 16+ - no Postgres installed`
- 3 min: `template/web/node_modules/.bin/tsc not found - ClientCodeTest.generatedBladeTsTypeChecksWithTsc failed`
- 5 min: `MainTest.theAgentOnThisComputerIsTheFirstAdmin and ObservabilityAndStoppingTest.sigtermShutdownHookInBladeMainStopsCleanlyAfterDrainingRequests fail in container because /.dockerenv file triggers isContainer() while child processes lack BLA`

Attempt 2:

- 10 min: `MainTest#theAgentOnThisComputerIsTheFirstAdmin failed because BladeRuntime.isContainer() detects /.dockerenv and refuses to start without BLADE_URL. Test expects offline mode.`
- 10 min: `ObservabilityAndStoppingTest#sigtermShutdownHookInBladeMainStopsCleanlyAfterDrainingRequests failed because Blade child process also hit container detection.`
- 2 min: `ClientCodeTest#generatedBladeTsTypeChecksWithTscAndFailsWhenJavaRecordFieldChanges failed because template/web/node_modules/.bin/tsc was not present.`

Attempt 3:

- 6 min: `No JDK 27 installed. Downloaded and configured Eclipse Temurin JDK 27 EA from Adoptium.`
- 2 min: `No Node 24+. Container had Node 18.`
- 3 min: `No Postgres 16+ installed.`
- 2 min: `Postgres failed to start: could not create lock file in /var/run/postgresql (no root)`
- 4 min: `ClientCodeTest: Could not locate template/web/node_modules/.bin/tsc`
- 5 min: `MainTest.theAgentOnThisComputerIsTheFirstAdmin and ObservabilityAndStoppingTest.sigtermShutdownHookInBladeMainStopsCleanlyAfterDrainingRequests failed because /.dockerenv exists triggering isContainer() check in child processes without BLAD`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
