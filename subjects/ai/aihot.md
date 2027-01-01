# AIHOT

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/KKKKhazix/AIHOT, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/aihot

## Pinned environment

- Project commit: `589f79eff09470b31ba8a7f1d9eb62d36ff2be6c`
- Test commit: `589f79eff09470b31ba8a7f1d9eb62d36ff2be6c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4.3 to 12.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 12.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/53d23ea8-5db4-4801-8cee-0b0e0d92a10e) |
| 2 | pass | 100 | 17 | 7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c7141d90-fb57-414e-bd88-c36fb1240fa4) |
| 3 | pass | 100 | 7 | 4.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f387acf2-fa1f-4eed-b3ab-6ab4833fc288) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Node.js 18 installed but project requires >=24.11`
- 5 min: `PostgreSQL not installed and no root to apt install`
- 1 min: `DATABASE_URL with ?host=/tmp caused PostgreSQL to reject 'host' config parameter`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
