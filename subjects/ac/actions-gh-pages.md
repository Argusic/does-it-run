# actions-gh-pages

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/peaceiris/actions-gh-pages, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/actions-gh-pages

## Pinned environment

- Project commit: `09d8f313dcc84179c9f28dbbbe1f06f3ca174008`
- Test commit: `09d8f313dcc84179c9f28dbbbe1f06f3ca174008`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 1.7 to 2.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 2.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b8c95ce7-e392-47d6-ae28-381cd3b07194) |
| 2 | pass with mocks | 92 | 2 | 1.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/41c17588-ef01-4c57-89d6-ee43dfb46f54) |
| 3 | pass with mocks | 92 | 1.5 | 2 | 1 | 1 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/69e0d170-ddc7-40a0-8e51-12bee96b83d7) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Container has Node 18.19.1 but project requires >=24.0.0`

Attempt 3:

- 1.5 min: `System Node.js is v18.19.1 but package.json requires >=24.0.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
