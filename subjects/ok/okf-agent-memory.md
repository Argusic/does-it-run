# okf-agent-memory

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/okf-memory/okf-agent-memory, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/okf-agent-memory

## Pinned environment

- Project commit: `007ab4325fb46069f520f353a6c6b58ce957159e`
- Test commit: `007ab4325fb46069f520f353a6c6b58ce957159e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.7 to 9.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7.5 | 9.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5213f01a-f266-4964-b091-dc120c336870) |
| 2 | pass | 100 | 3 | 3.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ac03461a-22f1-4c6b-9b13-db1049a528a5) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
