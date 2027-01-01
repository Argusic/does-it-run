# Amphion

**Verdict: runs.** Argusic Score 89.6 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/open-mmlab/Amphion, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/amphion

## Pinned environment

- Project commit: `26f6883110181f1dbfe95c70a7c7dbaf4de5f42a`
- Test commit: `26f6883110181f1dbfe95c70a7c7dbaf4de5f42a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible, real run
- Valid runs: 3; wall time 22.5 to 34.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 18 | 25.1 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/60fe3cb8-a6da-4543-b5fb-c091176947ad) |
| 2 | fail | 76.67 | 22.1 | 22.5 | 6 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/e2c9e98e-18a8-4796-882e-2644e290c55d) |
| 3 | pass | 100 | 35 | 34.3 | 4 | 4 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/9b6544ef-ce59-421d-9f6d-733c20fa4602) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `pyworld, pysptk, pesq, webrtcvad failed to build from source: missing python3-dev (Python.h header). No root access to install it.`
- 1 min: `Multiple missing __init__.py files in modules/ subdirectories (modules/base, modules/diffusion/bidilconv, modules/diffusion/karras, modules/diffusion/unet, modules/flow, modules/naturalpseech2, modules/wenet_extractor/*)`
- 1 min: `fairseq missing version.txt - failed pip install from git`
- 1 min: `librosa 0.9.1 requires pkg_resources from setuptools; newer setuptools broke it`
- 1 min: `lhotse not installed (required by modules/general)`
- 1 min: `transformers 5.x missing soxr dependency for Wav2Vec2`

Attempt 2:

- `pyworld, pyworld, pesq, pysptk, webrtcvad failed to build: missing Python.h headers (python3-dev not installed, no root access)`
- 3 min: `librosa 0.9.1 fails at import due to pkg_resources missing in newer setuptools; torch 2.15.0 requires setuptools>=77.0.3`
- 5 min: `fairseq cannot be pip installed because omegaconf version constraint conflicts with hydra-core`
- 1 min: `wenet_extractor conv2d.py imports Union from wrong module under PyTorch 2.15`
- 1 min: `monotonic_align Cython extension fails: missing Python.h`

Attempt 3:

- 5 min: `Python 3.12 required but env.sh specifies 3.9 - incompatible package versions`
- 8 min: `Python.h not found - C extensions (pyworld, pysptk, webrtcvad, pesq) failed to compile`
- 5 min: `fairseq incompatible with Python 3.12 dataclass strict mode`
- 3 min: `monotonic_align Cython extension not properly built`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
