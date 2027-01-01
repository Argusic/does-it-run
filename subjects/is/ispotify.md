# ISpotify

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/RubinLabs26/ISpotify, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/ispotify

## Pinned environment

- Project commit: `b694116fd638fb9bc31a3b608efce03998cfec6a`
- Test commit: `b694116fd638fb9bc31a3b608efce03998cfec6a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 1.1 to 1.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.2 | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a5a4d75b-3daf-4a32-af8b-f37505590504) |
| 2 | pass with mocks | 92 | 1.5 | 1.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/9e48a855-c9cb-4435-b29d-25e5d458237f) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `Missing system package libxcb-cursor0 prevents Qt XCB platform plugin from loading (PySide6 >=6.5 requirement). The offscreen platform works correctly.`
- `PulseAudio service unavailable in container (pa_context_connect() failed) , harmless for a headless test environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
