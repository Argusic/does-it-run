# lumreels

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lumtekvn/lumreels, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/lumreels

## Pinned environment

- Project commit: `161897ab2cf90f7e1396f157bd9ce6e8d2ad0d75`
- Test commit: `161897ab2cf90f7e1396f157bd9ce6e8d2ad0d75`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 4.1 to 7.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 10 | 7.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/1d0ce99f-a078-43c1-8396-79825ea19830) |
| 2 | pass with mocks | 92 | 8 | 4.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/bb5dcb1a-e90b-4091-96a9-dd5c3088272f) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18 is installed but project requires >=22`
- 3 min: `No Chrome/Chromium installed`
- 2 min: `Chrome sandbox fails in container (no unprivileged user namespaces)`
- 1 min: `HyperFrames refuses ~/.cache with group/other write permissions`

Attempt 2:

- 2 min: `Node.js v18.19.1 provided, project requires >=22`
- 2 min: `No Chrome/Chromium binary found on system`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
