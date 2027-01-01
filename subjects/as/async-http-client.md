# async-http-client

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AsyncHttpClient/async-http-client, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/async-http-client

## Pinned environment

- Project commit: `b95ca65cc97b3a26acda1a3d6e24d21fac0a2365`
- Test commit: `b95ca65cc97b3a26acda1a3d6e24d21fac0a2365`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 10.6 to 33 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 30.1 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/85a71dde-f56c-4e9a-91fa-38b66bcd12ad) |
| 2 | pass | 100 | 10 | 10.6 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/403f8972-3cc8-4a3d-9caf-335b35302e89) |
| 3 | pass | 100 | 3 | 33 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/042d0441-ef84-480c-aa11-9bbb490c8d2a) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `JDK 11 not installed in container`

Attempt 2:

- 4 min: `No JDK installed (java: not found); mvnw could not run`
- 5 min: `maven-gpg-plugin failed in verify phase: Cannot run program "gpg" (No such file or directory), no signer available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
