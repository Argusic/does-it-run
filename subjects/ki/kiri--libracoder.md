# kiri

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/libracoder/kiri, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/run/f5e021de-91ea-4d3a-a4c3-2d0a487fc8f5

## Pinned environment

- Project commit: `260cf66b9b56963a0170857c2b4306c38814e108`
- Test commit: `260cf66b9b56963a0170857c2b4306c38814e108`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 4.1 to 7.1 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 7 | 7.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/f5e021de-91ea-4d3a-a4c3-2d0a487fc8f5) |
| 2 | pass | 100 | 35 | 5.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5bc426aa-bec0-4c88-9ad2-e1e4fbd2c46f) |
| 3 | pass | 100 | 3 | 4.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/aa821606-d426-4f5d-a24e-c5e043df2531) |

## What was observed on a clean machine

Attempt 1:

- `5 kiri-init layer tests fail when run as non-root: tar unpack tries to chown entries to uid 0 (PermissionDenied)`

Attempt 2:

- 10 min: `5 kiri-init tests failed with 'PermissionDenied: failed to set ownerships to uid=0, gid=0' because tar-rs set_preserve_ownerships(true) calls fchown(0,0) which fails as non-root`

Attempt 3:

- 2 min: `5 layer tests failed because tar-rs tried to chown entries to uid 0 (requires root), running as non-root user`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
