# alpaca-java

**Verdict: could not verify.** Argusic Score 80 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Petersoj/alpaca-java, licensed MIT, written in Java.

Evidence and recordings: https://argusic.com/subject/alpaca-java

## Pinned environment

- Project commit: `74ca77afe313049d4cf71169d21391905be3e96b`
- Test commit: `74ca77afe313049d4cf71169d21391905be3e96b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 2; wall time 7.5 to 14 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 13 | 14 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f9e27dd1-b9a8-4e97-95b5-8c118c4eda6c) |
| 2 | fail | 80 | 3 | 7.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/b466b6a3-2ad1-4a1b-9833-136a619b387d) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `JDK 25 not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
