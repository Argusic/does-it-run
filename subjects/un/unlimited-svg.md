# Unlimited-SVG

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/baidu/Unlimited-SVG, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/unlimited-svg

## Pinned environment

- Project commit: `d6460dc16fc7c1daba989afedf7c86dcb60ce481`
- Test commit: `d6460dc16fc7c1daba989afedf7c86dcb60ce481`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 5.4 to 6.9 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 8 | 5.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/2327a4af-a24e-4517-8a3c-8e264c62cd5a) |
| 2 | pass with mocks | 92 | 38 | 6.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/45f12093-22b0-4c96-82a7-af80740b69da) |

## What was observed on a clean machine

Attempt 1:

- 25 min: `infer_hf.py killed by SIGKILL - model requires CUDA GPU but none available`
- 3 min: `uv not found initially`

Attempt 2:

- 3 min: `uv not available in container; pip --user blocked by PEP 668`
- 5 min: `No NVIDIA GPU / CUDA available; model requires BF16-capable GPU for inference`
- 8 min: `Transformers safetensors metadata=None bug in low_cpu_mem_usage=True path`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
