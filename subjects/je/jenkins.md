# jenkins

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jenkinsci/jenkins, licensed MIT, written in Java.

Evidence and recordings: https://argusic.com/subject/jenkins

## Pinned environment

- Project commit: `70d3bbb786faf41b097e0a1c373ea3052ed3354f`
- Test commit: `70d3bbb786faf41b097e0a1c373ea3052ed3354f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 16.2 to 22.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 16.2 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/612c8f4e-242d-41d7-95c7-039297ec0430) |
| 2 | pass | 100 | 16 | 17.1 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/79abf214-9324-43e3-95e1-ee4ee12e31e0) |
| 3 | pass | 100 | 22 | 22.9 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/4a4031a6-2a0f-44cb-a777-55b24168f02a) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Maven frontend-maven-plugin downloaded corrupted Node v24.21.0 archive from repo.jenkins-ci.org (EOFException during extraction)`

Attempt 3:

- 4 min: `No JDK or Maven pre-installed in container`
- 1 min: `Node.js v18 is too old for vitest 5 (needs node:util.styleText from Node>=21)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
