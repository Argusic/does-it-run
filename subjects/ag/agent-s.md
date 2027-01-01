# Agent-S

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/simular-ai/Agent-S, licensed Apache-2.0, written in Swift.

Evidence and recordings: https://argusic.com/subject/agent-s

## Pinned environment

- Project commit: `3aa272d23d2994c7bbde1acbbe0ef8e8d06b8693`
- Test commit: `3aa272d23d2994c7bbde1acbbe0ef8e8d06b8693`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 3.7 to 8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 10 | 4.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/c9254293-85fe-4333-94be-8c523a51c536) |
| 2 | pass with mocks | 92 | 5 | 8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/10e3d3ed-ffa6-43e5-8809-27bb87a794b7) |
| 3 | pass with mocks | 92 | 3 | 3.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/662334f7-1d77-4c7b-bfff-da562d8739e2) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `setup.py python_requires '<=3.12' incompatible with Python 3.12.3`
- 3 min: `mouseinfo requires system package python3-tk on Linux (no root access)`

Attempt 2:

- 1 min: `python_requires constraint in setup.py excludes Python 3.12.3, causing pip install to fail`

Attempt 3:

- 1 min: `setup.py python_requires '<=3.12' excluded Python 3.12.3`
- 1 min: `Externally-managed system Python blocked pip install`
- 0.5 min: `Missing ~/.Xauthority caused X11 auth failure`
- 1 min: `mouseinfo sys.exit() on missing tkinter (system package, no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
