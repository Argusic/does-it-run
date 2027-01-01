# all-uncensored-ai

**Verdict: runs.** Argusic Score 83.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/51bodila/all-uncensored-ai, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/all-uncensored-ai

## Pinned environment

- Project commit: `0d7c7959d86e98bacabc4623c743ae481bc9a73b`
- Test commit: `0d7c7959d86e98bacabc4623c743ae481bc9a73b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 1.9 to 2.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.05 | 1.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3e7b3325-c191-4b2a-aa4d-d06feee4ae51) |
| 2 | fail | 50 | 0.2 | 2.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c9f7073c-a760-48db-b79c-1b5a1b31ae40) |
| 3 | pass | 100 | 0 | 2.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7d048d03-cf35-4c00-9f1f-636bf235103f) |

## What was observed on a clean machine

Attempt 1:

- `Ollama install requires root (sudo) for the official installer script from ollama.com`

Attempt 2:

- 5 min: `Ollama cannot be installed without root in this container (Linux: install.sh needs sudo). Full install requires Ollama binary + model download (18.7 GB for the recommended pick).`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
