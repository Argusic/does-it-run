# nuki_hub

**Verdict: could not verify.** Argusic Score 35 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/technyon/nuki_hub, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/nuki-hub

## Pinned environment

- Project commit: `e0aa97aab3974835d6f7b9d113cfaef9a28f8d2e`
- Test commit: `e0aa97aab3974835d6f7b9d113cfaef9a28f8d2e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 2; wall time 5.2 to 111 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 5.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6d54774c-850b-4949-b219-0ec3e381fd7a) |
| 2 | fail | 50 | 62.7 | 111 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/d73a19a9-4d26-4c80-8b37-b63a85c0ceee) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Missing git submodule lib/nuki_ble`
- 35 min: `SCons tool-scons@4.40801.0 vs tool-scons@4.41101.0 version conflict causes package deletion mid-build`
- 10 min: `OOM killer terminates cc1plus during parallel compilation`
- `Post-build script fails: /work/repo/updater/release/esp32/updater.bin not found`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
