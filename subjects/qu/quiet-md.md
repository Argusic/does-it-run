# quiet-md

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/s1dashu/quiet-md, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/quiet-md

## Pinned environment

- Project commit: `bdbc1464d0a0134d08ebf7ad3fdbd36a5b0e04b3`
- Test commit: `bdbc1464d0a0134d08ebf7ad3fdbd36a5b0e04b3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 68.1 to 68.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 68 | 68.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/14690da2-c1f4-43e5-9c27-6539519d7d54) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Rust toolchain not installed`
- 3 min: `fontconfig.pc missing (no libfontconfig-dev)`
- 5 min: `Linker could not find -lxcb, -lfontconfig, -lxkbcommon, -lxkbcommon-x11 (no -dev packages)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
