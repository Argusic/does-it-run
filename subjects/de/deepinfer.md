# DeepInfer

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/deepseek-ai/DeepInfer, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/deepinfer

## Pinned environment

- Project commit: `9bd9cf243fc53ef9afbf8f04d391d989117d6ab9`
- Test commit: `9bd9cf243fc53ef9afbf8f04d391d989117d6ab9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 10.8 to 30.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 12 | 30.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f1ca96dc-254d-43a0-88a3-72f564af8fff) |
| 2 | pass with mocks | 92 | 10 | 10.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/a32fe684-a953-4d15-8503-eb94f79ed648) |
| 3 | pass with mocks | 92 | 35 | 12.5 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/0c6de98e-6699-417f-9f6e-dda217d02d11) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `C extension (deepinfer._C) cannot be compiled: nvcc not available, CUDA_HOME not found in container`
- 2 min: `tile_kernels pip package hangs at import (CUDA init)`
- 3 min: `Vendor submodules (DeepEP, FlashMLA, DeepSelect, DeepGEMM) empty, cannot build without CUDA`

Attempt 2:

- 3 min: `Missing Python.h (python3-dev not installed) prevents compiling C++ CUDA extension`
- 1 min: `torch.cuda.Event() called at module level in deepinfer/ve/schema.py fails on CPU torch`
- 2 min: `Vendor packages deep_ep, deep_gemm, flash_mla, deep_select not built (no CUDA)`
- `No CUDA/NPU hardware available`

Attempt 3:

- 10 min: `No CUDA 13 or Ascend NPU hardware available; C++ extension deepinfer._C cannot be compiled from source.`
- 3 min: `torch.cuda.Event() raises RuntimeError on CPU-only PyTorch 2.13.0+cpu when deepinfer/ve/schema.py runs module-level code.`
- 5 min: `Vendor packages (deep_ep, deep_gemm, flash_mla, deep_select) are not installed; they require CUDA build and are imported transitively by deepinfer modules.`
- `test_sequence.py relies on real C++ Sequence class and encode_compressed function; stubs cannot replicate constructor/validation behavior.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
