# WhisperLive

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/collabora/WhisperLive, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/whisperlive

## Pinned environment

- Project commit: `99cbc1c33b35c372b4790975f819dfde62f3e74a`
- Test commit: `99cbc1c33b35c372b4790975f819dfde62f3e74a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 6.9 to 15.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 10.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/31a1c20b-8765-4012-a90e-41d1f3814369) |
| 2 | pass | 100 | 25 | 15.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/1f50bff7-337d-436c-9e69-5c8fc14d91d9) |
| 3 | pass with mocks | 92 | 7 | 6.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/a5090940-a0f2-4712-9b49-2f26c52583d2) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `PyAudio build failed: missing python3-dev and portaudio19-dev (no root access for apt)`
- 1 min: `Missing test dependency: jiwer module not installed`
- 1 min: `VAD model download failed: wget not available in container`
- 1 min: `test_vad_extended.py mocked subprocess.run instead of urllib.request.urlretrieve after the code change`

Attempt 2:

- 8 min: `pyaudio failed touild from source - missing portaudio.h and Python.h (no root)`
- 3 min: `VAD download failed - wget not available`
- 2 min: `VAD download test mocked ubprocess.run after the patch`

Attempt 3:

- 3 min: `PyAudio requires portaudio19-dev system package to build from source`
- 1 min: `VAD download uses wget which is not installed in the container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
