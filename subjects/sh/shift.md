# shift

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/chen9965/shift, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/shift

## Pinned environment

- Project commit: `775136b4298cf15411d96376f4d31441648fff1f`
- Test commit: `775136b4298cf15411d96376f4d31441648fff1f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.5 to 2.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 2.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/339470bb-8faf-49cc-9a2a-95799db0fb47) |
| 2 | pass | 100 | 5 | 1.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a3311e27-3e8c-4c6b-8e47-dc30d3106941) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 installed, project requires >=24`

Attempt 2:

- 2 min: `System Node.js is v18.19.1 but project requires >=24.0.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
