# kosha

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/decover-tech/kosha, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/kosha

## Pinned environment

- Project commit: `7df9950da1d888e1f19936ad9041bf1b6619f74b`
- Test commit: `7df9950da1d888e1f19936ad9041bf1b6619f74b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 27.9 to 28.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 27.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6a0bb23a-0421-46d7-8211-16785d934dc4) |
| 2 | pass | 100 | 26 | 28.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/638dd299-b38a-453c-93b3-ebf7c810d716) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `rustc and cargo not found in container`
- 1 min: `Server FATAL: cannot create /var/lib/kosha/data: Permission denied`
- 3 min: `Server process died in background due to shell/timing issues with timeout wrapper`
- `Test operator_credential_routes_need_the_admin_credential fails with 400: admin API requires postgres feature`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
