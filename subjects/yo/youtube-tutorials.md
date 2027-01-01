# youtube-tutorials

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/owainlewis/youtube-tutorials, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/youtube-tutorials

## Pinned environment

- Project commit: `5b3d3c9a136dc797c0da1427406c9a53fefbee5c`
- Test commit: `5b3d3c9a136dc797c0da1427406c9a53fefbee5c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 3.7 to 6.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 6 | 6.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/6671cb3a-8638-4c0d-b9ae-c6e60c3eb887) |
| 2 | pass | 100 | 38 | 3.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/b23ec1b5-9238-4b32-ac64-f491f0050679) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `just command not found (Python 'just' package is wrong; need casey/just binary)`
- 1 min: `python-dateutil missing (dependency of Python 'just' package)`
- 1 min: `terraform not found (needed for audit-terraform and deploy-ai-on-gcp tests)`
- 1 min: `go not found (needed for micro-neo tests)`

Attempt 2:

- 3 min: `just: command not found , required by Justfile recipes and test suite`
- 2 min: `terraform: command not found , required by audit-terraform check for .tf formatting`
- 3 min: `uv: command not found , required by micro-agents-demo and nano-agent tutorial tests`
- 2 min: `go: command not found , required by micro-neo tutorial tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
