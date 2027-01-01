# arc.codes

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/architect/arc.codes, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/arc-codes

## Pinned environment

- Project commit: `0adb642eaebd2ae45a324bafd1c0f0152c657c69`
- Test commit: `0adb642eaebd2ae45a324bafd1c0f0152c657c69`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.8 to 4.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.15 | 4.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/29842cdf-2282-4a95-a566-be36bd35e679) |
| 2 | pass | 100 | 1 | 2.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3c3e5bd7-f9b6-489f-a190-e5523cc35845) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Node.js v18 was too old (requires >=20); @architect/architect@12 required >=22`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
