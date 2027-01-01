# Sung

**Verdict: runs.** Argusic Score 92.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/yappologistic/Sung, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/sung

## Pinned environment

- Project commit: `e29f4922a3bfc2063dfd99ef7eaabf8146fd606e`
- Test commit: `e29f4922a3bfc2063dfd99ef7eaabf8146fd606e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 66.6 to 80.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 85.33 | 37 | 80.5 | 6 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/ce8d07d4-50b6-4c11-877e-48e746b498cc) |
| 2 | pass | 100 | 66 | 66.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ff55d0af-89fe-4a5e-ae8c-d7c3a166f704) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Missing system dev packages: libpipewire-0.3-dev, libasound2-dev, libclang-dev`
- 2 min: `Broken relative symlinks in extracted debs for libpipewire-0.3.so and libasound.so`
- 3 min: `bindgen could not find pipewire/version.h and stdbool.h headers`
- 2 min: `Linker (rust-lld) could not find -lpipewire-0.3 and -lasound`
- `pipewire server binary not installed; 1 audio test (plugs::a_sink_that_goes...) fails with NotFound`
- `Rune-based test binaries (sung-theme, sung-assets, rusty-glass) killed by SIGKILL (OOM) during compilation`

Attempt 2:

- 10 min: `Missing system -dev packages: libpipewire-0.3-dev, libasound2-dev, libclang-dev, libllvm18 (no root)`
- 2 min: `Missing stdbool.h for clang bindgen`
- 15 min: `Test failures: sung-audio(plugs), sung-catalog(helper), sung-covers(film) - all need PipeWire runtime or container-specific env`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
