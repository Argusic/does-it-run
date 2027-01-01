# mygo

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/egoist/mygo, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/mygo

## Pinned environment

- Project commit: `b0604652c0e9e84550ebf6c7e5bfbb359b32e050`
- Test commit: `b0604652c0e9e84550ebf6c7e5bfbb359b32e050`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 8.7 to 21.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4.3 | 11.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/9af2bfce-9363-4732-9130-f9032e60aff5) |
| 2 | fail | 20 | n/a | 21.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b9313d95-bbc0-4919-af3b-9ba450b7ec29) |
| 3 | pass | 100 | 8 | 8.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/518d46de-3a73-42e5-b4c7-f019ceec2f23) |

## What was observed on a clean machine

Attempt 1:

- `No GPU render node (/dev/dri/renderD*): AST display-only DRM driver, no 3D`
- `WebKitGTK (libwebkit2gtk-4.1.so.0) not installed`

Attempt 3:

- `WebKitGTK not installed: libwebkit2gtk-4.1.so.0 not found`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
