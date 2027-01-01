# MyDouyin

**Verdict: runs.** Argusic Score 56.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/margbug01/MyDouyin, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/mydouyin

## Pinned environment

- Project commit: `d4c80d9c4e7b584d7dfba9b5ba9b8e4835c45fca`
- Test commit: `d4c80d9c4e7b584d7dfba9b5ba9b8e4835c45fca`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 10.1 to 39.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 34 | 39.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2a47bea9-525f-4927-8c52-e48c72064311) |
| 2 | fail | 20 | n/a | 16 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4eaa8c40-d761-4491-bad4-bfd5006f1129) |
| 3 | fail | 50 | 8 | 10.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/be0a36da-0e7a-4c36-bfc1-d6af4ed79f41) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go 1.27.3 was not pre-installed in the container`
- 15 min: `Build failed: media.File, media.Live, media.VideoDecoder, media.WarmVideo, media.Layer undefined , macOS/Windows-only types missing on Linux`
- `App tests: 15 of 337 fail , 7 due to Linux media stubs returning errors as expected, 8 due to headless Xvfb font/rendering differences`

Attempt 3:

- 0.5 min: `Go 1.27.3 toolchain not available in PATH; auto-downloaded via GOTOOLCHAIN`
- 3 min: `internal/media: undefined platform-specific types on Linux (File, Live, VideoDecoder, Layer, WarmVideo)`
- 0.5 min: `cmd/drama-preview: //go:embed clips/*.mp4 fails with no matching files`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
