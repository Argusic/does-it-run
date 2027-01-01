# gpt-with-taste

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/NB-Corp/gpt-with-taste, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/gpt-with-taste

## Pinned environment

- Project commit: `f4b569274a16cbf0268e802620dd863f44efcefd`
- Test commit: `f4b569274a16cbf0268e802620dd863f44efcefd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.3 to 2.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 1.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/02ed6cb3-ffa6-4304-81c5-ec663d858878) |
| 2 | pass | 100 | 3 | 2.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/7bf23fb2-eb47-4fa3-84df-6a0f9a79cbc3) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js 18 was installed but project requires >=22`

Attempt 2:

- 2 min: `Node.js 22+ required but system has Node.js 18.19.1`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
