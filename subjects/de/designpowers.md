# designpowers

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Owl-Listener/designpowers, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/designpowers

## Pinned environment

- Project commit: `cb00757da9d554591fa78d27aa1854d60a05c4f7`
- Test commit: `cb00757da9d554591fa78d27aa1854d60a05c4f7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1.5 to 3.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 1.5 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/52c6ee5b-ccf7-4311-9c3f-e33380a3f122) |
| 2 | pass with mocks | 92 | 3 | 3.2 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/6b2e55a1-a6a8-4a06-9708-6235975db0f6) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Library index out of date: 10 upstream brands missing from pinned snapshot`
- 1 min: `shoot.js uses require() but package.json has type:module , ReferenceError at runtime`

Attempt 2:

- 1 min: `scripts/shoot.js uses require() but package.json has type: module`
- 2 min: `Playwright not listed in package.json dependencies`
- 1 min: `Playwright v1.65.2 requires Node 20+, container has Node 18.19.1`
- 1 min: `npx playwright install --with-deps fails without root (su: Authentication failure)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
