# next-drupal

**Verdict: runs with mocks.** Argusic Score 89.5 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/chapter-three/next-drupal, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/next-drupal

## Pinned environment

- Project commit: `80a89f1466bcdc980b4de529241b42de296b2a7d`
- Test commit: `80a89f1466bcdc980b4de529241b42de296b2a7d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 14 to 38.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 14 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/03573e01-33b3-4eb1-9c01-8d68077fb3ac) |
| 2 | pass with mocks | 87 | 25 | 38.3 | 4 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/7cbae9f7-9750-4cbd-b142-7c583075dc98) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `yarn not found in container`
- 5 min: `No Drupal backend available for integration tests`

Attempt 2:

- 2 min: `yarn command not found, used npx proxy`
- 1 min: `Missing .env file for tests (DRUPAL_BASE_URL undefined)`
- 15 min: `Tests require running Drupal HTTP server (PHP unavailable, no root)`
- 5 min: `13 tests still fail requiring real Drupal error edge cases`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
