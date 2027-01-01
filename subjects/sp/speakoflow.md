# SpeakoFlow

**Verdict: could not verify.** Argusic Score 30 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AbhishekBarali/SpeakoFlow, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/speakoflow

## Pinned environment

- Project commit: `d6321032f35230f6e185f19812264ec2c8e206ee`
- Test commit: `d6321032f35230f6e185f19812264ec2c8e206ee`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 25.1 to 60.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | 24 | 25.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1da35e8f-9347-45aa-aa27-4438e5f8fb42) |
| 2 | fail | 40 | 77 | 60.2 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4034c7e5-f8cd-49e3-b11a-aaf3830df600) |

## What was observed on a clean machine

Attempt 1:

- 24 min: `bun install frontend succeeded but Rust/Tauri backend build fails: missing ~70 system -dev packages (libgtk-3-dev, libwebkit2gtk-4.1-dev, libpipewire-0.3-dev, libvulkan-dev, libclang-18-dev, etc.) requiring root to install`

Attempt 2:

- 77 min: `Frontend 'bun run build' succeeded (TypeScript/JS). Rust compilation of all ~900 crates succeeds. Final link fails: whisper.cpp ggml-vulkan SPIR-V shader symbols (add_f16_f16_f16_len etc.) are undefined because the Vulkan shader compiler pi`
- `Rust backend link fails: SPIR-V shader symbols from ggml-vulkan are unresolved in the final binary (whisper-rs-sys builds vulkan shaders but the generated .o from glslc isn't linked). This needs either a full Vulkan SDK with working SPIRV-T`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
