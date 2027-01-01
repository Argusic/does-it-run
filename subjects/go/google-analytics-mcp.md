# google-analytics-mcp

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/googleanalytics/google-analytics-mcp, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/google-analytics-mcp

## Pinned environment

- Project commit: `32503a91ba23fc53ce9bc3a4778e458d7156d362`
- Test commit: `32503a91ba23fc53ce9bc3a4778e458d7156d362`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 1.9 to 3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 2.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4a5fa62c-b908-4d94-92be-83022b6286b9) |
| 2 | pass with mocks | 92 | 0.5 | 3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3cf8b1c8-1e28-4369-a347-eed56c7e9b6c) |
| 3 | pass | 100 | 3 | 1.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8de52e58-a16c-4e8b-b9ac-fc4868e9b112) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
