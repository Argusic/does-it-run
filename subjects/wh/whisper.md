# whisper

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/openai/whisper, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/whisper

## Pinned environment

- Project commit: `86098128c0b4f24f0e2aa2994de830614b474227`
- Test commit: `86098128c0b4f24f0e2aa2994de830614b474227`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 15.5 to 15.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 15.5 | 1 | 1 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/01f8004c-ec56-4525-99e5-bfb148786fac) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `externally-managed-environment prevents system-wide pip install`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
