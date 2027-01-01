# dryforge-plugin

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dryforge-ai/dryforge-plugin, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/dryforge-plugin

## Pinned environment

- Project commit: `07f092a54ad90f56d994bb902fa2a2394e0f14d0`
- Test commit: `07f092a54ad90f56d994bb902fa2a2394e0f14d0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 1.1 to 2.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2.3 | 2.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b65f1b0a-772d-4f32-8513-362aa2bad21e) |
| 2 | pass | 100 | 0.5 | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a1ac2084-d31a-4cdd-9e0c-e490750428b0) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
