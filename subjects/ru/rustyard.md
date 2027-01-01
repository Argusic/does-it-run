# rustyard

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rustyardorg/rustyard, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/rustyard

## Pinned environment

- Project commit: `ddbdab3c5e3a33f08cdd050746726a33e46b0667`
- Test commit: `ddbdab3c5e3a33f08cdd050746726a33e46b0667`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 8.9 to 15.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 15.9 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a0b29633-a5a0-42cb-9318-d0b957509e32) |
| 2 | pass | 100 | 9 | 8.9 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/05e633b9-73c5-47ea-921a-d28b5cc6d4c6) |

## What was observed on a clean machine

Attempt 1:

- 0.25 min: `Rust toolchain not installed`
- `Missing libxkbcommon-dev and libwayland-dev (no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
