# forall

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/astrio-labs/forall, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/forall

## Pinned environment

- Project commit: `d42a7c5cec85947bdd8e4a01973eb69aa84449f0`
- Test commit: `d42a7c5cec85947bdd8e4a01973eb69aa84449f0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.1 to 2.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1.5 | 2.1 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/96aa653d-3780-4f6e-b0ff-7d958f90436e) |
| 2 | pass | 100 | 0.48 | 2.3 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/ca950e3c-33d1-4d0a-ae1a-4086910b8777) |

## What was observed on a clean machine

Attempt 2:

- 0.16 min: `Rust toolchain not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
