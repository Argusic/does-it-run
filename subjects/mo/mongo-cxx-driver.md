# mongo-cxx-driver

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mongodb/mongo-cxx-driver, licensed Apache-2.0, written in C++.

Evidence and recordings: https://argusic.com/subject/mongo-cxx-driver

## Pinned environment

- Project commit: `87b0d6830003195a7cb527534d6be5e6dda9952a`
- Test commit: `87b0d6830003195a7cb527534d6be5e6dda9952a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 8.7 to 16.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 40 | 16.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3d598788-817f-4c31-b4ae-ca7ed466e1d7) |
| 2 | pass | 100 | 12 | 8.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/99e902c3-01fc-4a1e-8198-ca2b16300b9b) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `3 CTest targets failed with 'no such command: configureFailPoint' (CommandNotFound) because mongod lacked --setParameter enableTestCommands=1`

Attempt 2:

- 3 min: `cmake --install failed to find pkg-config .pc files for bsoncxx and mongocxx because they're generated as custom command targets that hadn't been built yet`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
