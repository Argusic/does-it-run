# chapar

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/chapar-rest/chapar, licensed BSD-3-Clause, written in Go.

Evidence and recordings: https://argusic.com/subject/chapar

## Pinned environment

- Project commit: `bfbb761a79d83d37e065f8937a94be650ed21b5e`
- Test commit: `bfbb761a79d83d37e065f8937a94be650ed21b5e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.5 to 8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/1cf05b93-9631-4aaa-9d08-782c52d03d08) |
| 2 | pass | 100 | 2 | 2.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/f4851965-bb1a-4e2f-907c-29b66edafdd9) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go not installed in container`
- 4 min: `Missing X11 and GL development headers for GPU build (X11/Xlib.h, GL/glx.h)`
- 1 min: `Linker could not find -lGL, -lX11, etc. (no .so symlinks in prefix)`

Attempt 2:

- 2 min: `Go binary not found in PATH`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
