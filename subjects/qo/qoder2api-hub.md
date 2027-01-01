# qoder2api-hub

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/shuishuipingan/qoder2api-hub, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/qoder2api-hub

## Pinned environment

- Project commit: `fd7a3740b7523af6e9abf1c1eb7c8338da6c1056`
- Test commit: `fd7a3740b7523af6e9abf1c1eb7c8338da6c1056`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 2.1 to 3.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.1 | 2.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ce469214-40cf-426b-80a3-5be2b7845eab) |
| 2 | pass with mocks | 92 | 0.5 | 3.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7e628c4b-963b-4637-b1d6-32fbdf9f2944) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
