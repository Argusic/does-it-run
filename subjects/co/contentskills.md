# contentskills

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/blotato/contentskills, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/contentskills

## Pinned environment

- Project commit: `e3e234cd48cd545a96ed61061bcf9731d7d590b7`
- Test commit: `e3e234cd48cd545a96ed61061bcf9731d7d590b7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 5.2 to 24.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 24.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c45854b1-e622-4a14-9ec7-c19b6b1d265b) |
| 2 | pass | 100 | 5 | 5.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/434ed2a6-8199-4a03-9687-4fee24933715) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Node.js 18.19.1 installed; project requires >=22`
- 1 min: `uv not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
