# proxyfor

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sigoden/proxyfor, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/proxyfor

## Pinned environment

- Project commit: `7743aa5b3308d7d7ce7632943888cea80b533ab6`
- Test commit: `7743aa5b3308d7d7ce7632943888cea80b533ab6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4 to 6.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 4 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/3aa0fd65-c527-4c88-8a0a-540377e3537d) |
| 2 | pass | 100 | 9 | 6.1 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/28fdb01a-ce60-4d42-9c1d-322bb8df5fe8) |

## What was observed on a clean machine

Attempt 1:

- 2.5 min: `Rust toolchain (rustc/cargo) not installed in the container - no /usr/bin/rustc, no /home/runner/.cargo/bin, and none available via apt without root permissions`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
