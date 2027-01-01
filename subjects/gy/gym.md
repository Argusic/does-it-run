# Gym

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/NVIDIA-NeMo/Gym, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/gym

## Pinned environment

- Project commit: `ba3eeeb0a60df9a7cd3bb9d2c1f36cabb0a493b5`
- Test commit: `ba3eeeb0a60df9a7cd3bb9d2c1f36cabb0a493b5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 59.6 to 67.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 67.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/72ab83fd-fa56-4c07-b1d5-6e4eee1ff34d) |
| 2 | pass | 80 | 8 | 59.6 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e704e858-527e-4939-af26-4f4319ab7071) |

## What was observed on a clean machine

Attempt 1:

- `Node.js v18 in container cannot run OpenCode ES-module plugin tests (test_browsecomp_opencode_configs.py) , 'import' in .js fails without "type": "module" in package.json, which the bundle lacks`

Attempt 2:

- 2 min: `3 browsecomp_opencode plugin tests fail because nemo_gym_receipts.js uses 'import { appendFileSync } from "node:fs"' requiring Node.js 22+ but container has Node.js 18.19.1`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
