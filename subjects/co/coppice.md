# coppice

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/fertile-org/coppice, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/coppice

## Pinned environment

- Project commit: `c992a9d019def55733fc9b595835b1ca6e49ec57`
- Test commit: `c992a9d019def55733fc9b595835b1ca6e49ec57`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 73.2 to 73.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 73.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/d7c03d11-d1d4-448e-b2a3-c1644aaf5132) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `coppice-config unit test race condition: loads_defaults_without_files failed when run in parallel with logs_dir_from_env`
- 5 min: `Missing psql binary for desktop app_role integration test`
- 15 min: `Missing zsh for integration_host_env tests`
- 15 min: `Missing gpg/gpg-agent for desktop apt-repo tests`
- 3 min: `Node.js 18 too old for web dependencies (marked@16 requires >=20)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
