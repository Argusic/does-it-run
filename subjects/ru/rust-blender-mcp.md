# rust-blender-mcp

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/EL4CTEO/rust-blender-mcp, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/rust-blender-mcp

## Pinned environment

- Project commit: `a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13`
- Test commit: `a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 7.3 to 11.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 8 | 7.3 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/f6f32077-31da-47db-9e13-7ed97459a1e9) |
| 2 | pass | 100 | 8 | 11.9 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e85e3797-2e56-4493-aa06-6dca88e12796) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
