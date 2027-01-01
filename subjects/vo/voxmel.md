# VoxMel

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/VoxDance-Lab/VoxMel, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/voxmel

## Pinned environment

- Project commit: `09655359ec906b481d6347b2956e0ff39e3334bc`
- Test commit: `09655359ec906b481d6347b2956e0ff39e3334bc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 5.2 to 19 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 28 | 19 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/ec7875f1-e103-411d-a0a9-fa4a24850ba0) |
| 2 | fail | 20 | n/a | 5.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f3184df1-0df6-48e2-b86a-d982a46efe8b) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `PEP 668 system-packages policy blocked direct pip install`
- 10 min: `pip install -e . hung on large dependency graph resolution`
- 5 min: `torchaudio 2.11.1 required torchcodec with missing libnvrtc.so`
- 8 min: `Mock model config needed multiple parameter adjustments`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
