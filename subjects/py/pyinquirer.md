# PyInquirer

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/CITGuru/PyInquirer, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/pyinquirer

## Pinned environment

- Project commit: `8da2ca7ffbe2d97d849f57159eac7672524efcfb`
- Test commit: `8da2ca7ffbe2d97d849f57159eac7672524efcfb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 8.8 to 8.8 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 8.8 | 1 | 1 | [run](https://argusic.com/run/b519d248-b794-4961-b0f6-da3d4cf35439) |

## What was observed on a clean machine

Attempt 1:

- 7 min: `6 test failures due to prompt_toolkit 3.x output format changes: prompt_toolkit 3.x no longer redraws the prompt answer line before the next question, and user input is echoed back in the PTY output stream`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
