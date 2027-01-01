# QUANT

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/noqter/QUANT, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/quant

## Pinned environment

- Project commit: `4d9a823c13bc51b5db1326f2fc35e24f56b58af8`
- Test commit: `4d9a823c13bc51b5db1326f2fc35e24f56b58af8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 8 to 21.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/96762a14-e5f6-484a-a2ed-c69292dd2663) |
| 2 | pass | 100 | 20 | 21.7 | 4 | 4 | standard | reviewed on 2026-12-27 | [run](https://argusic.com/run/3cfdee34-d667-465f-a732-c2d84e39cfe0) |

## What was observed on a clean machine

Attempt 1:

- `tests::pictures failed: ONNX Runtime not available (libonnxruntime.so)`

Attempt 2:

- 3 min: `ALSA development headers (libasound2-dev) missing for alsa-sys crate`
- 3 min: `Linker could not find -lasound (broken symlink in extracted dev package)`
- 6 min: `Missing runtime tools: yt-dlp, ONNX Runtime (libonnxruntime.so), u2netp.onnx model, tesseract`
- 2 min: `Tesseract OCR tests failed because TESSDATA_PREFIX not set to tessdata directory`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
