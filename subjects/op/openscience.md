# openscience

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/synthetic-sciences/openscience, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/openscience

## Pinned environment

- Project commit: `539bff49900b302e3e96df8c50e1668fbd02228e`
- Test commit: `539bff49900b302e3e96df8c50e1668fbd02228e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 14.4 to 77.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 42 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e3fc4f68-8c13-4aef-b094-007fd7b5614f) |
| 2 | fail | 20 | n/a | 77.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/659da0ba-469e-428c-b06a-92b1ab0461ee) |
| 3 | pass | 100 | 8 | 14.4 | 4 | 4 | standard | reviewed on 2026-12-27 | [run](https://argusic.com/run/f869687d-9694-486d-a5fd-0b16f0489c99) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `bun is not installed on the system; binary was downloaded directly from GitHub releases and installed manually`
- 1 min: `Vite build fails with 'crypto.hash is not a function' when invoked via Node 18.19.1; Vite requires Node 20.19+`
- `gitleaks is not on PATH; pre-commit hook will fail without it`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
