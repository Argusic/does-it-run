# mlx-audio

**Verdict: runs with mocks.** Argusic Score 82.4 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Blaizzy/mlx-audio, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/run/f3da1484-bf49-4b16-8d52-452be46ab0e4

## Pinned environment

- Project commit: `4ab7e6f7dedd69a136cfaa318c5dc8aed5119446`
- Test commit: `4ab7e6f7dedd69a136cfaa318c5dc8aed5119446`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 8.2 to 16.5 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 7.5 | 8.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/f3da1484-bf49-4b16-8d52-452be46ab0e4) |
| 2 | fail | 73.33 | 5 | 11.1 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/bf7aba0d-7b9b-46ec-b6ee-cd8a302c54f2) |
| 3 | pass with mocks | 82 | 28 | 16.5 | 4 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/eb408604-249e-4f6e-9859-efb10f9bfafc) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `mlx.core imported libmlx.so but libmlx.so was not bundled with the base pip install on Linux (Apple Silicon-only by default)`
- 1 min: `pip install failed due to externally-managed-environment (PEP 668)`
- 1 min: `webrtcvad failed to build from source (needs Python.h / python3-dev, not available)`
- 1.5 min: `sounddevice requires PortAudio runtime library (libportaudio2 not available)`

Attempt 2:

- 1 min: `webrtcvad cannot build: missing Python.h (python3-dev not installed, no root)`
- 1 min: `mlx wheel missing libmlx.so on Linux; mlx[cpu] extra required`
- 2 min: `TTS --help crashed at module level because audio_player imports portaudio-dependent sounddevice`

Attempt 3:

- 15 min: `libmlx.so not found on Linux x86_64 , mlx is Apple Silicon only`
- 3 min: `webrtcvad failed to build , needs python3-dev for C compilation (no root access)`
- 1 min: `sounddevice requires PortAudio system library (not available, no root)`
- 5 min: `15 STS tests fail because MLX runtime operations (conv1d, as_strided, etc.) cannot be faithfully mocked with numpy`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
