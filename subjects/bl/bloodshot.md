# bloodshot

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/anomalyco/bloodshot, licensed MIT, written in C.

Evidence and recordings: https://argusic.com/subject/bloodshot

## Pinned environment

- Project commit: `67cda49874a2c4e285961708e5a622000dabffab`
- Test commit: `67cda49874a2c4e285961708e5a622000dabffab`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 22.4 to 49.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 22.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6e6c9803-e132-4955-9408-ee0f12198093) |
| 2 | pass | 100 | 49 | 49.7 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/47c2e344-9fd9-485a-a5a2-ad0f04481d66) |
| 3 | pass | 100 | 34 | 33.8 | 2 | 2 | standard | reviewed on 2026-12-30 | [run](https://argusic.com/run/2a8d9fbb-a75f-462d-9600-ff7071dea9cf) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Missing clang with C23 #embed support`
- 1 min: `18 missing Linux build dependencies (FFmpeg dev, libpng-dev, cairo-dev, freetype-dev, etc.)`
- 5 min: `send_bytes const uint8_t* incompatible with AVIOContext write_packet callback`
- 3 min: `Missing runtime .so versioned files for linking`
- 16 min: `Missing Wayland/XCB/xkbcommon/X11 headers`
- 20 min: `No GPU available for headless rendering`
- 2 min: `-L flags rejected by clang -Werror during compile step`

Attempt 3:

- 34 min: `Missing Linux build dependencies: clang, FFmpeg/libavcodec/libavformat/libavutil/libswscale dev headers, libpng/zlib/cairo/freetype/fontconfig/harfbuzz/fribidi/libexif/glu/icu dev headers, wgpu-native`
- 1 min: `FFmpeg 7.x incompatible function pointer type (const uint8_t* vs uint8_t*) in src/linux/linear_writer.c:189`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
