# RealtimeTTS

**Verdict: runs.** Argusic Score 92.4 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/KoljaB/RealtimeTTS, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/realtimetts

## Pinned environment

- Project commit: `50abd79cfb6033fe2781abc7c97291fe70dcc3ea`
- Test commit: `50abd79cfb6033fe2781abc7c97291fe70dcc3ea`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 4.9 to 13 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12.4 | 13 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/1aba2784-6116-4266-a203-04c7b71937bc) |
| 2 | pass with mocks | 85.33 | 14 | 5.3 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f76bb4af-8baf-44f7-9dbe-7de445bbf4f0) |
| 3 | pass with mocks | 92 | 13 | 4.9 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/6fe1bcfb-d7b7-4cd4-a774-5bf37c8fdf7a) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `PyAudio failed to build: missing python3-dev and portaudio19-dev headers (no root access)`
- 1 min: `realtimetts[system] install failed because pyaudio build dependency failed`
- `ssh-keygen not available - release guard CLI attestation test fails`
- `SystemEngine pyttsx3 requires espeak/espeak-ng (no system TTS in container)`

Attempt 2:

- 3 min: `PyAudio failed to build from source: missing system headers (python3-dev, portaudio19-dev). No root access to install them.`
- 2 min: `SystemEngine requires espeak-ng system binary for pyttsx3, not available and cannot install without root`
- `test_release_guard_cli.py::test_cli_attests_signed_wheel_sdist_and_current_runtime fails because ssh-keygen is not installed`

Attempt 3:

- 1 min: `Python venv creation required because system python is externally managed (PEP 668)`
- 3 min: `PyAudio build failed: missing Python.h (python3-dev + portaudio19-dev not available as root)`
- 5 min: `pyttsx3/SystemEngine failed: missing espeak-ng and its libpcaudio/libsonic dependencies`
- 2 min: `No ALSA audio device in container: PyAudio open failed with Invalid output device`
- 1 min: `Test test_release_guard_cli missing ssh-keygen`
- `Test test_qwen_emotions needs internet to download reference assets`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
