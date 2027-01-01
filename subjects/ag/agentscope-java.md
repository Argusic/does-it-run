# agentscope-java

**Verdict: runs.** Argusic Score 90.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/agentscope-ai/agentscope-java, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/agentscope-java

## Pinned environment

- Project commit: `857e3e6cf1af09abb5a422f882635c3f15f82e34`
- Test commit: `857e3e6cf1af09abb5a422f882635c3f15f82e34`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services, no run possible
- Valid runs: 3; wall time 12.2 to 79 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 79 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3444116c-b127-4e13-b0e3-fcea866d18af) |
| 2 | pass with mocks | 92 | 3.2 | 59.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f90b86b9-fdd6-4ca7-9154-3610d381f0cb) |
| 3 | fail | 80 | 3.1 | 12.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/b1401162-3023-4db3-8e2a-aa10515373ef) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `JDK 17 not pre-installed in container`
- 2 min: `Maven not pre-installed in container`
- 0.5 min: `Maven tarball truncated on first download attempt`

Attempt 3:

- 2.5 min: `JDK 17+ not pre-installed in the container`
- 0.5 min: `Maven 3.9+ not pre-installed in the container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
