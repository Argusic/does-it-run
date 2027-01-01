# micrometer

**Verdict: runs.** Argusic Score 66.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/micrometer-metrics/micrometer, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/micrometer

## Pinned environment

- Project commit: `85e64cfa1c4d0fbb2b4accd468c2dc438c24a1e8`
- Test commit: `85e64cfa1c4d0fbb2b4accd468c2dc438c24a1e8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 29.9 to 83.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 83.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2d5eba56-cbaa-469a-8f60-785af52a01fb) |
| 2 | pass | 88 | 32 | 29.9 | 5 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/be9b6d85-f61e-414b-ad33-5337b1eabbef) |
| 3 | pass | 92 | 35 | 30.3 | 5 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/6fdd2c7d-d9b7-4215-8ea0-a37a39636639) |

## What was observed on a clean machine

Attempt 2:

- 9 min: `No Java JDK in container - JAVA_HOME not set, java command not found`
- 20 min: `nebula.publish-verification plugin substitutes project(':micrometer-core') with external Maven Central artifact micrometer-core:1.17.0, causing NoSuchMethodError: DefaultMeterObservationHandler.builder() at test runtime`
- `DynatraceMeterRegistryTest.shouldTrackPercentilesWhenDynatraceSummaryInstrumentsNotUsed fails - LongTaskTimer percentile export wrong values`
- `StatsdMeterRegistryPublishTest.resumeSendingMetrics_whenServerIntermittentlyFails timeout`
- `TimedHandlerTest (jetty12) - expected 2 request count got 1`

Attempt 3:

- 15 min: `No JDK/Gradle installed in container; build could not start.`
- 10 min: `JVM errors: java.security.InvalidAlgorithmParameterException trustAnchors must be non-empty; Failed to load default.policy; Error loading java.security file.`
- 10 min: `docs test compile fail: cannot find symbol ObservationKeyValue/ObservationKeyValueAnnotationHandler/Cardinality.`
- 3 min: `Hazelcast dereferencedCacheIsGarbageCollected failed x3 (GC timing).`
- 5 min: `2 residual test failures in JettyClientMetricsWithObservationTest and TimedHandlerTest.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
