# sirix

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sirixdb/sirix, licensed BSD-3-Clause, written in Java.

Evidence and recordings: https://argusic.com/subject/sirix

## Pinned environment

- Project commit: `6593fab009d661e857a491b35c0fd4238f80fb12`
- Test commit: `6593fab009d661e857a491b35c0fd4238f80fb12`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 56.6 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d629d067-05d3-47a5-a217-8d626a20c586) |
| 2 | pass | 100 | 56 | 56.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c83438e7-8b4e-462f-bcb6-62d9fe143870) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `No Java JDK installed in container`
- 15 min: `Test JVM OOM-killed (cgroup limit 8GB, default JVM heap ~188GB on 755GB host)`
- 5 min: `sirix-rest-api tests require Docker for Keycloak auth container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
