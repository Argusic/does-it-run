# audiotext

**Verdict: runs.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/HenestrosaDev/audiotext, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/audiotext

## Pinned environment

- Project commit: `b0c5e5092871413c7a8f242da5ad3f4bd767ce8b`
- Test commit: `b0c5e5092871413c7a8f242da5ad3f4bd767ce8b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 8.4 to 15.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 9 | 8.4 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/efa56f02-99d1-4746-9382-a3638534774f) |
| 2 | pass with mocks | 72 | 14.3 | 15.2 | 1 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/69ba5055-2c4c-47d4-83ee-8f5c6ffdf42a) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Missing system packages: python3-tk, libtk8.6, libtcl8.6, tk8.6-blt2.5 (tkinter not available for Python 3.12)`
- 1 min: `Missing system package: libportaudio2 (sounddevice could not find PortAudio)`

Attempt 2:

- 3.2 min: `tkinter C extension (_tkinter) not available: python3-tk cannot be installed without root (no apt sudo). 21 test_views.py tests and full GUI launch require real Tk display backend.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
