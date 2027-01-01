# hyperswitch

**Verdict: could not verify.** Argusic Score 20 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/juspay/hyperswitch, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/hyperswitch

## Pinned environment

- Project commit: `1d71d94d2e2e1c72f3ede13abebc24132997685f`
- Test commit: `1d71d94d2e2e1c72f3ede13abebc24132997685f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 3; wall time 71.7 to 96.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f244e2b5-a2ec-4992-bb35-83996e3e59e0) |
| 1 | fail | 20 | n/a | 71.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f12e5f50-9e73-4705-947d-6e6db971e98d) |
| 2 | fail | 20 | 75 | 96.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4d438d97-9c72-4224-8162-79a0af83e008) |

## What was observed on a clean machine

Attempt 2:

- 45 min: `diesel crate compilation fails with SIGKILL due to container cgroup memory limit of 8 GiB when building with 128-column-tables feature`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
