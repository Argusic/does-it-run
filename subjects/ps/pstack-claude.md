# pstack-claude

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/michael-denyer/pstack-claude, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/pstack-claude

## Pinned environment

- Project commit: `c02fd4922b25ee005f42042463d741d236c2c35e`
- Test commit: `c02fd4922b25ee005f42042463d741d236c2c35e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1 to 8.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 3.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8853165c-8926-4e36-b386-ede8ae5f6e23) |
| 2 | pass | 100 | 5 | 8.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8688d83d-cd74-4b74-9fe1-d1ef6c698a03) |
| 3 | pass | 100 | 3 | 1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a4ae4997-d65d-4e20-949b-4d6451d61d4f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `bun not available on system (requires unzip for shell installer)`
- 1 min: `skills@1.5.23 CLI requires Node >= 22.20.0 but system has Node 18`

Attempt 2:

- 1.5 min: `bun binary not installed in the container`

Attempt 3:

- 2 min: `unzip not available, bun install script failed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
