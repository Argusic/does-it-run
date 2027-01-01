# forall-mcp

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/astrio-labs/forall-mcp, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/forall-mcp

## Pinned environment

- Project commit: `804ec8000347b02be26a7d1e6b45672c1a8d6eef`
- Test commit: `804ec8000347b02be26a7d1e6b45672c1a8d6eef`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1.8 to 4.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 4.6 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/107f4a39-fca0-4c0f-ad29-33d3e5588493) |
| 2 | pass with mocks | 92 | 2.1 | 1.8 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1c55fd69-ec67-489c-84bb-ebaf5be54e39) |

## What was observed on a clean machine

Attempt 2:

- `npm package requires node >=20 (container has 18.19.1)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
