# pansy

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pansy-ai/pansy, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/pansy

## Pinned environment

- Project commit: `2c32011859d269d193d3d02636bf33f5b47eb4be`
- Test commit: `2c32011859d269d193d3d02636bf33f5b47eb4be`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 11.5 to 12 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3 | 12 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/ac96ec1e-a8ea-46ec-9542-86a64fb2888a) |
| 2 | pass | 100 | 15 | 11.5 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1063cd0a-f58d-415b-b8f1-f055d3e8a8b0) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `test diagnoses_the_gateway_providers_and_agents failed , doctor.rs now also checks agent-cli-missing`

Attempt 2:

- 3 min: `Rust toolchain not installed; installed via rustup`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
