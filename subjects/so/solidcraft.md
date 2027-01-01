# solidcraft

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tangency-labs/solidcraft, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/solidcraft

## Pinned environment

- Project commit: `6422ef84d513343ae46434a6053fc530b44e17fb`
- Test commit: `6422ef84d513343ae46434a6053fc530b44e17fb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 62.8 to 118.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 90 | 61 | 62.8 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/ff06b09a-047b-4ba5-a801-d6fc1200370f) |
| 2 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/08f92454-212b-4da0-a0bd-b882867a3ee7) |
| 3 | timeout | none | 11 | 118.6 | 8 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/2c7f4fa5-55b9-4952-a36d-76412770d050) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `OOM (SIGKILL) during cadmpeg_ir compilation with default profile (756MB RAM insufficient for opt-level 2)`
- `Kernel/sketch/engine/doc test suites run extremely slowly on this hardware (>5 min each) under memory pressure`

Attempt 3:

- 0.1 min: `Rust toolchain was absent: rustc and cargo were not on PATH`
- 5 min: `solidcraft-cli --help exited 1 and printed usage as an error`
- 0.1 min: `Mesa printed repeated 'Failed to attach to x11 shm' errors under Xvfb`
- 16 min: `The doc-test job under cargo xtask test was OOM-killed in the 8 GB cgroup while cadmpeg-ir rustc was running alongside four heavy tests`
- 34 min: `Kernel boolean_props failed 4 sphere/box union cases because one face did not mesh; this matches the already-ignored #1648 regression seed`
- 10 min: `Engine robustness_goldens seeds 13, 67, and 94 reported FAILED`
- 67 min: `The engine library test binary was still running after 67 minutes and was stopped at the 104-minute overall limit, so its final summary is incomplete`
- 0.1 min: `rustfmt was missing from the minimal Rust profile`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
