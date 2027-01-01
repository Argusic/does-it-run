# libvlc-go

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/adrg/libvlc-go, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/libvlc-go

## Pinned environment

- Project commit: `1c8ee87bec88d45c85950080994869dd550bef42`
- Test commit: `1c8ee87bec88d45c85950080994869dd550bef42`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2 to 4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/b6b9cf22-dfad-4be6-9833-098d14f69e36) |
| 2 | pass | 100 | 3 | 2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/42daa503-e44e-49fd-81d7-7153ad2f5950) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `go toolchain not present`
- 1 min: `libVLC dev files and runtime libs missing`
- `no ALSA audio device in container`
- `missing VLC plugins caused libvlc_new to fail`

Attempt 2:

- 1 min: `Go not installed in container`
- 2 min: `libVLC development files not installed`
- `Linking: libidn.so.12 missing for libvlccore.so.9`
- `Init failed: VLC_PLUGIN_PATH not set`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
