# serverless-java-container

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/aws/serverless-java-container, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/serverless-java-container

## Pinned environment

- Project commit: `75822fea77d6bd2045c9cfad30d8e136122edec2`
- Test commit: `75822fea77d6bd2045c9cfad30d8e136122edec2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.1 to 13.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5.5 | 13.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/da6e0207-b65d-4e47-9702-cd3e173fd517) |
| 2 | pass | 100 | 26 | 13.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8d6b2eb7-6e75-4ac7-b4eb-7bdd2506920d) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `no JDK or Maven in container`
- 2 min: `maven compile failed on jersey module - test-jar for core not in local repo`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
