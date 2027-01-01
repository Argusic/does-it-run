# youtube-research-skills

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/TubeLabHQ/youtube-research-skills, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/youtube-research-skills

## Pinned environment

- Project commit: `a8a674681e5297ce700ba9393e11cff451f2768a`
- Test commit: `a8a674681e5297ce700ba9393e11cff451f2768a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 4 to 5.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 8 | 5.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/2fb78e72-0285-4e70-a49f-b1058d81a9c0) |
| 2 | fail | 80 | 8.5 | 4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/abb8c5bc-ac82-4590-87cd-b5629a7fb6d2) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `System Node.js v18.19.1 does not meet required >=20`

Attempt 2:

- 3 min: `npx skills add requires Node >=22.20.0 but system has Node 18.19.1. Downloaded Node 22.11.0 to run the install.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
