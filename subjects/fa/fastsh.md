# fastsh

**Verdict: could not verify.** Argusic Score 25 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/QwinkleTee/fastsh, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/fastsh

## Pinned environment

- Project commit: `768c27c4c48845333852ad8a34e519568f15d468`
- Test commit: `768c27c4c48845333852ad8a34e519568f15d468`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 2; wall time 4.1 to 37.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 40 | 37.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/7c84eaf0-e8ae-4f44-9a74-4a520f95e9f1) |
| 2 | fail | 0 | 5.2 | 4.1 | 2 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d6edeb00-49e4-4cfc-ae3e-55a972b9d263) |

## What was observed on a clean machine

Attempt 1:

- 30 min: `Cannot run Windows PE binaries: Wine 11.0 hangs during CPU initialization in container with 256 logical CPUs`
- 5 min: `Native Linux compilation fails: 18 errors from Windows-only APIs`

Attempt 2:

- 5.2 min: `Project targets x86_64-pc-windows-msvc only but container is Linux (Ubuntu 24.04)`
- `18 compilation errors: std::os::windows not available on Linux (3× E0433), file_attributes() not found (6× E0599), from_wide() not found (4× E0599), encode_wide() not found (5× E0599)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
