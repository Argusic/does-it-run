# openserp

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/karust/openserp, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/openserp

## Pinned environment

- Project commit: `98e48e6a8300fe2b5753d7de5f855afe951583f8`
- Test commit: `98e48e6a8300fe2b5753d7de5f855afe951583f8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 5.7 to 8.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5 | 8.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/92361b11-85f2-4550-bf98-b290f2cfb0ed) |
| 2 | pass | 100 | 0.5 | 5.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fc5f9cd8-f1d5-4d2a-bc14-a1fd0684e3ac) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
