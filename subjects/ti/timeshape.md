# timeshape

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/RomanIakovlev/timeshape, licensed MIT, written in Java.

Evidence and recordings: https://argusic.com/subject/timeshape

## Pinned environment

- Project commit: `13288b3829259117ea9db37605c6c7caac76ad47`
- Test commit: `13288b3829259117ea9db37605c6c7caac76ad47`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.6 to 11.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 11.3 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/4c92c0e3-78cb-4939-bc68-cad4a3ab3abe) |
| 2 | pass | 100 | 5 | 5.6 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a1b2ea4a-a607-4f47-a79c-4071f01e00e2) |

## What was observed on a clean machine

Attempt 1:

- 6 min: `JDK 17.0.2 / tzdata 2021 lacks America/Ciudad_Juarez zone ID used by 2026b boundary data`

Attempt 2:

- 1 min: `Java not installed in container`
- 1 min: `Maven not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
