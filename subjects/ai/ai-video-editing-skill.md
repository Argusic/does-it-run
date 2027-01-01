# ai-video-editing-skill

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/znyupup/ai-video-editing-skill, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/ai-video-editing-skill

## Pinned environment

- Project commit: `b6429ab550a64c595dc68d42c47cf2b489a50619`
- Test commit: `b6429ab550a64c595dc68d42c47cf2b489a50619`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 1.6 to 3.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.2 | 1.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/028afcd5-6e27-4398-b447-21f4dc45cf24) |
| 2 | pass with mocks | 92 | 3 | 3.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8cfe67aa-277c-4b41-b389-62402323f854) |

## What was observed on a clean machine

Attempt 1:

- 0.1 min: `Pillow python package not pre-installed; pip install failed due to externally-managed-environment restriction`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
