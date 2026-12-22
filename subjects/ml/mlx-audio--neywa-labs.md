# mlx-audio

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Neywa-Labs/mlx-audio, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/run/d5935054-e9c1-42bd-9e02-42f1e3885be2

## Pinned environment

- Project commit: `e0833581c52963ff52b9916dc6eace8ca870aae0`
- Test commit: `e0833581c52963ff52b9916dc6eace8ca870aae0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 9.9 to 39.2 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 38 | 39.2 | 13 | 13 | standard | not yet reviewed | [run](https://argusic.com/run/d5935054-e9c1-42bd-9e02-42f1e3885be2) |
| 2 | pass | 100 | 9 | 9.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/dcd1d7ce-d951-4e42-acff-76118058f3ad) |
| 3 | pass | 100 | 5 | 16.7 | 10 | 10 | standard | not yet reviewed | [run](https://argusic.com/run/96e90fa1-3145-486c-a1ea-896c0d273d6b) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `pip install -e '.[dev,server]' failed while building webrtcvad because Python.h was absent.`
- 2 min: `mlx==0.32.4 installed but importing mlx.core failed because libmlx.so was missing.`
- 4 min: `mlx_audio.tts.generate failed at import because sounddevice could not find PortAudio, even when --play was not requested.`
- 14 min: `The inference broker unconditionally created an MLX GPU stream; on the CPU-only Linux build the worker crashed and requests hung.`
- 1 min: `Optional-dependency tests failed with TypeError because a set was intersected with a list.`
- 2 min: `Optional-dependency resolve tests invoked system pip and failed under PEP 668.`
- 2 min: `GPU-only modelopt tests ran on the CPU-only MLX build and raised 'Cannot get gpu stream without gpu backend'.`
- 2 min: `Nemotron bfloat16 modelopt tests failed because CPU GatherMM supports only float32.`
- 8 min: `Kokoro generation failed after model load because misaki.en lacked num2words and spacy; the endpoint had already committed HTTP 200 and then closed with an empty body.`
- 5 min: `Qwen3-TTS routing tests fell through into native non-ICL generation and segfaulted on the CPU backend.`
- 3 min: `Spark TTS import failed because soxr was missing.`
- 2 min: `The Fish Drama3 decode-memory heuristic failed due to allocator bucket rounding.`
- 4 min: `PortAudio-dependent test collection failed because the native library was absent and system packages could not be installed.`

Attempt 2:

- 1 min: `PEP 668 externally-managed-environment blocked system pip install`
- 2 min: `webrtcvad build failed: Python.h not found, no root apt`
- 1 min: `sounddevice requires PortAudio system library, not packaged`
- 1 min: `mlx[cpu]==0.32.4 needed as separate package for Linux (mlx-core without GPU backend)`
- 1 min: `test_selective_scan GPU parametrize fails on CPU-only machine`

Attempt 3:

- 8 min: `mlx-0.32.4 base package from PyPI ships a .so stub that links libmlx.so which is not bundled , mlx does not run on Linux x86_64 without the cpu extra. The project pins mlx==0.32.4 which silently resolves to the macOS-only wheel on Linux.`
- 5 min: `PortAudio library not found , sounddevice raises OSError at import time.`
- 1 min: `webrtcvad C extension fails to compile: Python.h not found (no python3-dev).`
- `test_optional_deps.py calls pip install --dry-run system-wide which fails on externally-managed Python environment.`
- `test_nemotron_modelopt_strict_load_features_and_conversion fails: RuntimeError '[GatherMM::eval] Currently only supports float32' on CPU-only Linux.`
- `test_server_inference.py fails: server_inference.py creates mx.new_stream(mx.gpu) unconditionally, which fails without GPU backend.`
- `test_hybrid_verification_rollback with bfloat16=True fails on GPU-less system.`
- `test_selective_scan gpu parametrization fails on CPU-only.`
- `test_official_tree_converts_and_loads_in_every_mlx_quantization_mode segfaults in mlx CPU path.`
- `test_decode_memory_does_not_grow_with_the_chunk assertion failure: measured 136832 not less than 136592.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
