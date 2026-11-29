# Gym

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/NVIDIA-NeMo/Gym, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/gym

## Pinned environment

- Project commit: `ba3eeeb0a60df9a7cd3bb9d2c1f36cabb0a493b5`
- Test commit: `ba3eeeb0a60df9a7cd3bb9d2c1f36cabb0a493b5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 67.3 to 67.3 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 67.3 | 1 | 1 | [run](https://argusic.com/run/72ab83fd-fa56-4c07-b1d5-6e4eee1ff34d) |

## What was observed on a clean machine

Attempt 1:

- `Node.js v18 in container cannot run OpenCode ES-module plugin tests (test_browsecomp_opencode_configs.py) , 'import' in .js fails without "type": "module" in package.json, which the bundle lacks`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
