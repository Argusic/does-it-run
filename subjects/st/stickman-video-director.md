# stickman-video-director

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kaomei/stickman-video-director, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/stickman-video-director

## Pinned environment

- Project commit: `8ced4737b8d2aa7e8e371a493e6b6add9885c0da`
- Test commit: `8ced4737b8d2aa7e8e371a493e6b6add9885c0da`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 3.2 to 6.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 6.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/e488ad6e-f00f-4477-8392-7d606e489301) |
| 2 | pass | 100 | 0.5 | 3.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/64adf567-3cc7-4966-8187-53bd31f1fa68) |
| 3 | pass | 100 | 0.02 | 3.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e429d9e9-3750-4b18-89f3-82ca06c9a4c6) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Doctor check required node >=20, got 18.19.1`
- 5 min: `Pillow missing and macOS hardcoded font paths in a6_finish.py`
- 3 min: `verify-voice-continuity.py git show origin/main failed (shallow clone)`

Attempt 2:

- 0.5 min: `System Node.js is v18.19.1 but project requires >=20; native canvas binaries installed correctly regardless`
- 0.1 min: `verify-voice-continuity.py referenced origin/main which doesn't exist in detached FETCH_HEAD checkout`

Attempt 3:

- 0.5 min: `Node.js version check in doctor command required >=20 but container has v18.19.1`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
