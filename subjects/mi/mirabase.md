# mirabase

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mirabase/mirabase, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/mirabase

## Pinned environment

- Project commit: `8259a9057c79d563a822cde5431272c921a1c1c9`
- Test commit: `8259a9057c79d563a822cde5431272c921a1c1c9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 23.4 to 34.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 45 | 34.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/7052974e-dc36-4119-8a89-6b8db1990f4c) |
| 2 | pass | 100 | 23 | 23.4 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/36331062-b2d2-4df7-b5b4-d4550d6f0a92) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js 18 installed but project requires >=24`
- 1 min: `pnpm not available on PATH`
- 15 min: `ffmpeg 6.1.1 lacks HEIC/stream_group_component support, causing 6 test failures`
- `Engine requires PostgreSQL but Docker is unavailable in this container`

Attempt 2:

- 3 min: `ffprobe 6.1.1 does not support stream_group_component section (added in ffmpeg 7) used by sourceImagePixels for HEIC tile-grid measurement`
- 1 min: `ffmpeg 6.1.1 measures audio duration for a 1-second sine wave as 896ms instead of 1000ms`
- 2 min: `System ffmpeg 6.1.1 cannot parse HEIC files (moov atom not found)`
- 1 min: `Timing flake: aggregate-guards.test.ts expected random cell guard to complete within 50ms but this machine took 58ms`
- 1 min: `Pixel limit and restrictions tests assumed exactly 1 ffprobe call per test; the stream_group_component fallback adds a second call`
- 5 min: `Node.js 18.19.1 installed but project requires Node >=24; pnpm not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
