# maptoposter

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/originalankur/maptoposter, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/maptoposter

## Pinned environment

- Project commit: `6d03069f34558494ccc7fc2a7de87df7a7543fd5`
- Test commit: `6d03069f34558494ccc7fc2a7de87df7a7543fd5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 5.9 to 19.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 9.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b9cef8dd-3c85-4157-bb8e-df8a77e6cdaa) |
| 2 | pass | 100 | 2 | 5.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/24828632-6775-451d-8656-f58d3a1403df) |
| 3 | pass | 100 | 1 | 19.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0b6f6102-23d0-40b2-a029-a282331fb401) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `Overpass API responded 502 Gateway Timeout (server at capacity) on first fetch_graph attempt for Paris`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
