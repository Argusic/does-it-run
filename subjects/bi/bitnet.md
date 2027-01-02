# BitNet

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/microsoft/BitNet, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/bitnet

## Pinned environment

- Project commit: `0b341e582afbf9e1011f24744b554c96a3477eb5`
- Test commit: `0b341e582afbf9e1011f24744b554c96a3477eb5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 23.3 to 23.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 24 | 23.3 | 8 | 8 | standard | not yet reviewed | [run](https://argusic.com/run/bf80992b-cc84-459c-8f97-ce9a70d4ddea) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `git submodule not initialized`
- 1 min: `pip system protection blocked install`
- 5 min: `linker error: undefined dequantize_row_i2_s and quantize_i2_s in ggml-base.so`
- 1 min: `ggml-bitnet-mad.cpp failed: ggml-cpu-impl.h not found`
- 1 min: `PARALLEL_SIZE not declared in ggml-bitnet-mad.cpp`
- 2 min: `dequantize_row_i2_s still undefined after adding bitnet sources`
- 3 min: `dummy model generation failed: missing metadata keys in config.json`
- 1 min: `token_embd.weight shape mismatch (32002 vs 32000)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
