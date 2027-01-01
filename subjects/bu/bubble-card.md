# Bubble-Card

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Clooos/Bubble-Card, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/bubble-card

## Pinned environment

- Project commit: `9060893f9be103945f12d21471177e5a7c4f8b34`
- Test commit: `9060893f9be103945f12d21471177e5a7c4f8b34`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 0.8 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/33342ed8-7541-496b-a2de-c27ba9e224ea) |
| 2 | fail | 20 | n/a | 0.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ebd263a5-12d0-4a22-aa30-ddd1281e23d3) |
| 3 | pass | 100 | 30 | 4.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/dfc311c5-e900-4df4-8cbd-ca5b0f44cd26) |

## What was observed on a clean machine

Attempt 3:

- 15 min: `Object.defineProperty(globalThis, 'location', ...) silently fails on second call in Node.js 18, causing setLocationPathname/setLocationHash to not update the mock`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
