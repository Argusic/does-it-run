# ph-intercept

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/m00grin/ph-intercept, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/ph-intercept

## Pinned environment

- Project commit: `f42edc6b7654523a520aaa6be51418d953be7091`
- Test commit: `f42edc6b7654523a520aaa6be51418d953be7091`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 8 to 11.2 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5 | 11.2 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/673b7ee2-cf18-46fd-803c-4d40f5aa6f48) |
| 2 | pass | 100 | 28 | 8 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/7f87f782-37c0-411d-acc3-3e2b819d2b73) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Missing typing_extensions dependency`

Attempt 2:

- 1 min: `Static files missing from working tree (git checkout needed)`
- 2 min: `requirements.txt --require-hashes incompatible with pip resolver on Python 3.12`
- 5 min: `asyncio.start_server fails silently in this container`
- 5 min: `Background processes killed when shell command ends`
- 3 min: `localhost resolves to IPv6 (::1) causing connection refused`
- 2 min: `Mock Pi-hole stats format didn't match Pi-hole v6 API schema`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
