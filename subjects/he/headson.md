# headson

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kantord/headson, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/headson

## Pinned environment

- Project commit: `26ccc98d9e90150ff4c2d9a7299f7ad85544cd23`
- Test commit: `26ccc98d9e90150ff4c2d9a7299f7ad85544cd23`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.9 to 5.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 2.9 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e7875536-baaf-4bdc-9e32-e5b7b2c25ef3) |
| 2 | pass | 100 | 11 | 5.5 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/efe9e5d7-dd97-4273-9ded-b82b2e1e30f2) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `No Rust toolchain pre-installed in container`
- 1 min: `PEP 668 prevented direct pip install of maturin`
- 1 min: `maturin develop failed due to --group flag unsupported by pip 24.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
