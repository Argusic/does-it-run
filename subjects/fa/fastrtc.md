# fastrtc

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gradio-app/fastrtc, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/fastrtc

## Pinned environment

- Project commit: `f9395ea2c6515bcb52230de19362ca73e1661855`
- Test commit: `f9395ea2c6515bcb52230de19362ca73e1661855`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.6 to 31.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 6.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e07b13fe-51aa-49ba-b3de-992b1739a066) |
| 2 | pass | 100 | 10 | 31.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/98f20222-a4af-4df8-9ea1-ac7ccd0c54c9) |
| 3 | pass | 100 | 5 | 15.9 | 3 | 3 | standard | reviewed on 2026-12-27 | [run](https://argusic.com/run/0182d05f-77c5-46ae-800e-1dbcc8ae658c) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `test_tts_long_prompt failed: ModuleNotFoundError for 'kokoro_onnx'`

Attempt 2:

- 1 min: `test_tts.py failed with ModuleNotFoundError for kokoro_onnx`

Attempt 3:

- 5 min: `Missing optional dependency 'kokoro-onnx' for TTS tests`
- 3 min: `Kokoro-onnx 0.7.0 API change: _split_phonemes() signature expects max_length parameter`
- 5 min: `WebRTC tests failed because ValueError raised inside @pc.on('track') handler was swallowed by pyee event emitter instead of propagating`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
