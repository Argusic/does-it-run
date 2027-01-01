# whisper-asr-webservice

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ahmetoner/whisper-asr-webservice, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/whisper-asr-webservice

## Pinned environment

- Project commit: `ec32cd50b508412e0b8ebe81c26cd7a7dc900b7a`
- Test commit: `ec32cd50b508412e0b8ebe81c26cd7a7dc900b7a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 6.3 to 13.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 13.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/9df60faf-0ba6-4874-a15c-c0e5fd424511) |
| 2 | fail | 80 | 8.5 | 10.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/429055a2-2822-4705-998b-fdfb29c9529b) |
| 3 | pass | 100 | 20 | 6.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/9b9d2096-1d80-4173-bc25-15fd8195fb0c) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Poetry not pre-installed in container`

Attempt 2:

- 1 min: `PEP 668 (externally-managed-environment) blocked system-wide pip install of poetry`
- `FP16 not supported on CPU warning from whisper`

Attempt 3:

- 1 min: `System Python is externally managed (PEP 668); pip install poetry failed globally`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
