# isocast

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/anomalyco/isocast, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/isocast

## Pinned environment

- Project commit: `dd2d1038f10ae90e07bd08582881ba21aaeaa0cc`
- Test commit: `dd2d1038f10ae90e07bd08582881ba21aaeaa0cc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 35.4 to 44.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 44.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/376ca6f5-ad04-4315-9fce-2cca1de5c0a2) |
| 2 | pass | 100 | 28 | 35.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/7bc18fd0-b32f-4651-b31b-9d1f83f4316a) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `OpenH264 library was a broken 9-byte placeholder instead of the real Cisco binary`

Attempt 2:

- 15 min: `Missing system dev packages (libpipewire-0.3-dev, libspa-0.2-dev, libclang-common-18-dev, libclang-18-dev, libdrm-dev, libegl-dev, libopus-dev, libudev-dev, libwayland-dev, libfontconfig1-dev) for Rust FFI binding generation via pkg-config/`
- `isocast-ui and isocast-ui-interface OOM-killed during compilation (requires up to 18 GiB RAM per project docs)`
- `Vulkan GPU test failed in headless container: frames::tests::vulkan_target_readback_preserves_bgra_and_row_padding - no GPU found`
- 1 min: `OpenH264 codec not installed initially`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
