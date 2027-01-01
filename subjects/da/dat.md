# dat

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/hexinfo/dat, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/dat

## Pinned environment

- Project commit: `0f02caa188d2dcce32281fc7dde7b92f7a6da365`
- Test commit: `0f02caa188d2dcce32281fc7dde7b92f7a6da365`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 10.1 to 11.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 12 | 11.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/3fa4c762-87d6-4b72-94d2-6da7d6054c57) |
| 2 | pass with mocks | 92 | 9 | 10.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2a98a99c-011c-4985-a53b-fe737b9d2189) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `No Java or Maven installed in the container`
- 3 min: `Java security initialization failed: conf/security files were dangling symlinks to /etc/java-17-openjdk/... which didn't exist`
- 3 min: `SSL trustAnchors error: dummy cacerts had no real CA certificates`
- 1 min: `Maven exec:java failed for dat-cli due to parent POMs with ${revision} unresolved from remote repos`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
