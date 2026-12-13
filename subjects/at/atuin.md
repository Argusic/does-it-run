# atuin

**Verdict: runs.** Argusic Score 50 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/atuinsh/atuin, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/atuin

## Pinned environment

- Project commit: `1b812b3fcf84a381e3f82935cdc5ac924b7fb697`
- Test commit: `1b812b3fcf84a381e3f82935cdc5ac924b7fb697`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 70.2 to 79.1 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 7.5 | 70.2 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/90ea8537-28f3-4340-a094-39eac299f7ff) |
| 2 | fail | 20 | n/a | 79.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b6f6592e-2623-4038-b1d7-ada590cd56d9) |

## What was observed on a clean machine

Attempt 1:

- `atuin-daemon e2e test 'saboteur' fails to link: linker gets SIGBUS (out of memory) with 7+ rustc processes. The daemon library itself compiles fine, only the e2e test binary exceeds available memory during ld.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
