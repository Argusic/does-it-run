# busbar

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/GetBusbar/busbar, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/busbar

## Pinned environment

- Project commit: `b1f3db499a4a18fbab12da91994194e0d9be8923`
- Test commit: `b1f3db499a4a18fbab12da91994194e0d9be8923`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.9 to 17.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7.5 | 13.9 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1cef2b48-d270-487a-b01f-38a7bf7348ed) |
| 2 | pass | 100 | 3 | 17.5 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/cade528b-7e0d-46d7-9a9b-a34c5da39275) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Rust toolchain not installed in environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
