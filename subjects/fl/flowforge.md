# flowforge

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/relaticle/flowforge, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/flowforge

## Pinned environment

- Project commit: `7f1655396c104ec4055c9c6bb1271eadc316e892`
- Test commit: `7f1655396c104ec4055c9c6bb1271eadc316e892`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.5 to 4.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 3.5 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/d8dbd0b0-de0c-43ed-bc96-02e5cf24b674) |
| 2 | pass | 100 | 5.5 | 4.7 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/f993e723-811a-497f-8665-7b2af779d784) |

## What was observed on a clean machine

Attempt 2:

- 2.5 min: `PHP not found in container`
- 0.5 min: `Composer not found in container`
- 0.5 min: `ext-intl missing from the initial PHP 'common' build`
- `npm install had engine warnings for Node 18 vs required >=20`
- `PHPStan static analysis found 7 pre-existing type errors`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
