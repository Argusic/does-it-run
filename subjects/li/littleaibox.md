# LittleAIBox

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/diandiancha/LittleAIBox, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/littleaibox

## Pinned environment

- Project commit: `b552071a394a37da0bf4ca9e590aef2cea8549ea`
- Test commit: `b552071a394a37da0bf4ca9e590aef2cea8549ea`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 1.5 to 3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 2 | 3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/da3554f0-b6ef-41a2-9044-6097fc7f32a9) |
| 2 | pass | 100 | 1 | 1.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5cf120e8-3b5a-469e-92b1-7dcd482d2aad) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18.19.1 too old (requires ^20.19.0 || >=22.12.0)`

Attempt 2:

- 1 min: `Node.js v18.19.1 too old , project requires ^20.19.0 || >=22.12.0; crypto.hash missing and vite refuses to run`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
