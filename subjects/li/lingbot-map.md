# lingbot-map

**Verdict: could not verify.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Robbyant/lingbot-map, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/lingbot-map

## Pinned environment

- Project commit: `849e690bb086103637e44b1e91878d9d43a8bf0c`
- Test commit: `849e690bb086103637e44b1e91878d9d43a8bf0c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 3; wall time 8.9 to 20.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 3.2 | 8.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e07d5045-4fe1-45f2-aecd-93221232843a) |
| 2 | fail | 20 | n/a | 20.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6effdb81-9b38-443a-b9a1-bbd933791cf4) |
| 3 | fail | 80 | 1.2 | 13 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/da854408-c598-4c22-9d5b-7cbdb46688c2) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `min(scale_frames, S_true) in lingbot_map/aggregator/stream.py lines 340/353 raises RuntimeError when S_true/S_global is a tensor with >1 element`

Attempt 3:

- `WanRotaryPosEmbed forward crash when max_frame_num < patch_start_idx + max(pph, ppw) due to freqs table too small for spatial indexing`
- `FlashInfer not available (no CUDA GPU in container)`
- `No pretrained model weights found at model_path=''`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
