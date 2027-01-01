# helix

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/helix-editor/helix, licensed MPL-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/helix

## Pinned environment

- Project commit: `079a789e8cb08ead67f19e1971a1b7438b37354b`
- Test commit: `079a789e8cb08ead67f19e1971a1b7438b37354b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.2 to 17.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 7.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/651b0dcc-1384-44ea-9db1-50624faec54e) |
| 2 | pass | 100 | 6 | 6.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6f4da7f5-160c-4020-bd95-2e727eaa9103) |
| 3 | pass | 100 | 7.1 | 17.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/d9e76d39-df0e-43c7-8183-39d770360d85) |

## What was observed on a clean machine

Attempt 3:

- 0.2 min: `cargo and rustc were not installed in the container`
- 2 min: `After cargo install, hx --health reported that its runtime directories did not exist and no syntax queries were loaded`
- 3 min: `First PTY launch smoke test timed out because keystrokes were sent before Helix finished terminal capability queries`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
