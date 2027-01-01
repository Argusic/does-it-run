# social-media-research-skills

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ScrapeCreators/social-media-research-skills, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/social-media-research-skills

## Pinned environment

- Project commit: `64ba7b4dea71e130d2712ffb6c1c1024b3b7c4b2`
- Test commit: `64ba7b4dea71e130d2712ffb6c1c1024b3b7c4b2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 1.6 to 3.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5 | 2.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/0cc8adf4-5c55-40bd-b8da-724c7e54d2c4) |
| 2 | pass | 100 | 5 | 1.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/b530f448-1afc-451f-8f08-efbc4404a6b9) |
| 3 | pass with mocks | 92 | 20 | 3.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/db6b2b6f-1e5e-4be7-8b08-62a41980a829) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `PyYAML not installed; validate-skills.py fails`
- 2 min: `npx skills requires Node >=22.20.0 but system has v18.19.1`

Attempt 2:

- 2 min: `npx skills add failed with SyntaxError due to Node.js v18.19.1 (requires >=22.20.0)`
- 1 min: `Python PyYAML package not installed; validate-skills.py could not run`

Attempt 3:

- 5 min: `npx skills v1.11.0 requires Node >=22.20.0 but container has Node v18.19.1`
- 3 min: `PyYAML not installed - needed by validate-skills.py`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
