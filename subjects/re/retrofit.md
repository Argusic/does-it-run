# retrofit

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lysine-dev/retrofit, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/retrofit

## Pinned environment

- Project commit: `77000c5b35e99bf99e52c56444a41d3f114a0902`
- Test commit: `77000c5b35e99bf99e52c56444a41d3f114a0902`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 8.1 to 8.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8.5 | 8.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/89b02b02-e848-4f69-9202-617ef682db05) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `ErrorProne 2.54.0 requires Java 21 (class version 65.0); JDK 17 only supports up to 61.0`
- 1 min: `assertThat(response.body()).isNull() triggers NullArgumentForNonNullParameter in RetrofitTest.java:691`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
