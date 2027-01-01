# langchain4j

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/langchain4j/langchain4j, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/langchain4j

## Pinned environment

- Project commit: `591fafcf02402ce1090e8456e5a5b2a5ce598de9`
- Test commit: `591fafcf02402ce1090e8456e5a5b2a5ce598de9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 31.6 to 76.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 36.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5c0dd2b8-7937-465e-a52c-7463d5db60d4) |
| 2 | pass | 100 | 2 | 31.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d4e6b8ad-bd6d-45d6-81b4-c363e393d3db) |
| 3 | pass | 100 | 75 | 76.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fdacd219-b9d1-45c0-a7d5-19b924ac9971) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `No JDK installed in container - java command not found`

Attempt 2:

- 2 min: `No Java JDK or Maven pre-installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
