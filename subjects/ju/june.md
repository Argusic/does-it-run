# june

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mezbaul-h/june, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/june

## Pinned environment

- Project commit: `cecf18673b430ffaf94398cc1a26bad92e19bb94`
- Test commit: `cecf18673b430ffaf94398cc1a26bad92e19bb94`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 9.1 to 10.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 9.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2635b755-8915-4380-87fa-0d8b68abbbfd) |
| 2 | pass with mocks | 92 | 10 | 10.3 | 5 | 5 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/9306a25a-6857-4110-8d30-9596641f907b) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `PyAudio build fails without python3-dev and portaudio19-dev (no root)`
- 2 min: `pygame.mixer.init() crashes in headless container with no ALSA audio device`
- 3 min: `Ollama binary not available; ollama.HTTP client requires running server`
- 1 min: `PEP 668 blocks system pip install`
- 1 min: `Initial mock used GET for /api/show but ollama client uses POST`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
