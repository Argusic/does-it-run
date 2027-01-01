# ros-mcp-server

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/robotmcp/ros-mcp-server, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/ros-mcp-server

## Pinned environment

- Project commit: `476591ac058f58cae810cc775e50b51f8d3d757c`
- Test commit: `476591ac058f58cae810cc775e50b51f8d3d757c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.8 to 59.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 50 | 59.7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/777e6104-959f-4a47-a6fb-4e1b9d4284ee) |
| 2 | pass | 100 | 0.5 | 2.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4af76406-79f3-4bc6-9e65-8961b54ecbb5) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `System Python externally managed (PEP 668)`
- 1 min: `setuptools/wheel not in fresh venv`
- 45 min: `pip install -e .[dev] timed out downloading all deps at once`
- 5 min: `mcp 2.3.0 missing deps (opentelemetry-api, pyjwt, python-multipart)`
- 10 min: `Docker not available , integration tests skipped`

Attempt 2:

- 0.5 min: `Externally managed Python environment prevented system-wide pip install`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
