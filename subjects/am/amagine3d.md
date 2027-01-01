# Amagine3D

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/amagine-ai/Amagine3D, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/amagine3d

## Pinned environment

- Project commit: `fa63d138f4532f60b2174949e55d83da7335099e`
- Test commit: `fa63d138f4532f60b2174949e55d83da7335099e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.4 to 51.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.9 | 6.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/624b3ea4-b997-414a-a0da-50c0fa13bbd1) |
| 2 | pass | 100 | 5 | 51.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/3ffc64a1-e100-4a5c-bca3-351722034eeb) |
| 3 | pass | 100 | 8 | 7.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/eec5f4c9-582d-4621-af19-ba32bc33d1d4) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `System Node v18.19.1 below required >=22.19.0; npm ci refused the engine`
- 5 min: `a3d compile failed with CONTRACT.INTENT_MUTATED and invalid intent when the intent JSON path was passed as the scene argument`

Attempt 3:

- 1 min: `Node.js v18.19.1 present but project requires >=22.19.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
