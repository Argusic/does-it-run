# scroll-craft

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nateherkai/scroll-craft, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/scroll-craft

## Pinned environment

- Project commit: `75d81f74e83692add18cd7a8a8e078b8a887a579`
- Test commit: `75d81f74e83692add18cd7a8a8e078b8a887a579`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 4.4 to 12.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 11 | 12.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/a9680a78-0f19-47f4-aa54-906e02c00b24) |
| 2 | pass with mocks | 92 | 5 | 4.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f7e43dcf-cad5-4bd9-a2ed-57a5294a5691) |
| 3 | pass with mocks | 92 | 6.1 | 5.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/44625bd0-0a8d-423f-af89-b6f2604eb6fb) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `playwright-core@1.64.1 requires Node >=20 but container has Node 18.19.1, causing EBADENGINE warnings`
- 1 min: `Chrome not found on PATH or standard locations by doctor.mjs`

Attempt 2:

- 1 min: `playwright-core@1.65.0 requires Node 20+, but Node 18.19.1 is installed`
- 1 min: `Chrome not found at standard paths`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
