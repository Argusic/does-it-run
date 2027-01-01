# weaviate-python-client

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/weaviate/weaviate-python-client, licensed BSD-3-Clause, written in Python.

Evidence and recordings: https://argusic.com/subject/weaviate-python-client

## Pinned environment

- Project commit: `3aac4cdfc94356ba0a25da105bbf6a25e1264aee`
- Test commit: `3aac4cdfc94356ba0a25da105bbf6a25e1264aee`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 7.1 to 9.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 9.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/be2b8d50-3653-4513-b4d5-3de9762eb2dd) |
| 2 | pass with mocks | 92 | 2 | 7.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5628ae72-4873-4d51-aaee-30dc5395ca3a) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `Weaviate server binary dies between separate exec commands in the container - likely SIGHUP/process-group termination when the spawning shell session ends`
- 2 min: `pip install on system Python blocked by externally-managed-environment (PEP 668)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
