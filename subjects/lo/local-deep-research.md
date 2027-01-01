# local-deep-research

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/LearningCircuit/local-deep-research, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/local-deep-research

## Pinned environment

- Project commit: `2704df0e116bb7cbeb029b64964e01983999ecb2`
- Test commit: `2704df0e116bb7cbeb029b64964e01983999ecb2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 31.1 to 34.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 32 | 31.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/f7c2ab64-8fa9-44ed-8ebe-c6a26749c88d) |
| 2 | fail | 20 | n/a | 34.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0ceaf393-f1ec-46a7-aadc-4f50b671f085) |
| 3 | pass | 100 | 2 | 31.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/85cff7af-9ac2-4c66-9f3c-7ba9239118c9) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18.19.1 too old (<24)`

Attempt 3:

- `Node.js v18.19.1 from system apt too old for Vite 8 build (requires >=24)`
- 1 min: `Vite manifest missing , frontend would render without JS/CSS`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
