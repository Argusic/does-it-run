# armory

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Mathews-Tom/armory, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/armory

## Pinned environment

- Project commit: `ca902da10b1ec95702c2869fb9c04d8a9a387c55`
- Test commit: `ca902da10b1ec95702c2869fb9c04d8a9a387c55`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.4 to 2.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 2.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/150eeefa-7778-42c9-a59e-68cb340e9617) |
| 2 | pass | 100 | 1.5 | 2.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/b108a560-7887-4a6d-bc27-f320527fb1b4) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `Entry points armory-install and armory-search not callable via 'uv run' , pyproject.toml missing [tool.uv.package] = true`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
