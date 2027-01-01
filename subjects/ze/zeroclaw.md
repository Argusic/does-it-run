# zeroclaw

**Verdict: runs with mocks.** Argusic Score 44 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zeroclaw-labs/zeroclaw, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/zeroclaw

## Pinned environment

- Project commit: `d1ab3c0228b0cdddefa08ae75168d9f9f1277722`
- Test commit: `d1ab3c0228b0cdddefa08ae75168d9f9f1277722`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 3; wall time 23.2 to 73.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 73.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/347e187d-ff0a-4d82-8f95-47f70b154ce9) |
| 2 | pass with mocks | 92 | 7.5 | 23.2 | 1 | 1 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/08905a4c-fa49-4764-8d98-eec421a6a872) |
| 3 | fail | 20 | n/a | 51 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/08abeeeb-980a-4343-b7da-6752e57ddff9) |

## What was observed on a clean machine

Attempt 2:

- 0.01 min: `Test expects 'expect' binary for PTY regression test at tests/component/daemon_startup_feedback.rs:324. Binary not found: Os error (ENOENT)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
