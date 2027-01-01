# rattle

**Verdict: runs.** Argusic Score 97.5 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/anthropics/rattle, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/rattle

## Pinned environment

- Project commit: `3237c1496bb7566637d2bacf51c67d8c984d4e56`
- Test commit: `3237c1496bb7566637d2bacf51c67d8c984d4e56`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 44.5 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 62 | 62.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/3b80e507-c81b-4f1c-a51c-4dbb42cb7973) |
| 2 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1bcb88cd-301c-4252-8096-7dd45c26ae9f) |
| 3 | pass | 95 | 63 | 44.5 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/a966756f-dda2-4317-b4c7-0896a7ba643d) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `OOM Killed while compiling antt-elab with release profile (-C opt-level=3): cargo process killed by SIGKILL due to exceeding 755 MB RAM`
- 2 min: `Rustup installer failed: could not rename 'component' file - File exists`
- 3 min: `Nightly toolchain nightly-2026-08-15 missing cargo binary`
- 30 min: `Could not build full release profile - insufficient memory (requires 9+ GiB, only 755 MB available)`

Attempt 3:

- `Rattle compiler bootstrap failed: requires 32GB RAM (only 1GB available), cannot compile in this container`
- `antt-matches lib tests: 16 of 377 tests failed (pre-existing assertion failures)`
- `antt-elab lib test binary could not be compiled: out of memory (SIGKILL) due to LTO linking of many crate dependencies`
- `antt-core integration tests could not be compiled: out of memory`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
