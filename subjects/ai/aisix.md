# aisix

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/api7/aisix, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/aisix

## Pinned environment

- Project commit: `4b5178831851e7cef2c171ed4781d148af439e3c`
- Test commit: `4b5178831851e7cef2c171ed4781d148af439e3c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 17.9 to 40.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 17.9 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a67cfcc5-8eb4-4482-a753-96e3418af8d4) |
| 2 | pass with mocks | 92 | 30 | 40.3 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c29c0379-479f-4a55-994a-748f3c1cdbb8) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `protoc not found -- etcd-client build script requires protoc for proto compilation`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
