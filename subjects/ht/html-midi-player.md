# html-midi-player

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cifkao/html-midi-player, licensed BSD-2-Clause, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/html-midi-player

## Pinned environment

- Project commit: `da55a6ae195e18059200ea445d7b8064852240b0`
- Test commit: `da55a6ae195e18059200ea445d7b8064852240b0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.9 to 5.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 21 | 5.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/db28a4a5-da11-49ef-b6d7-eaebdf468e13) |
| 2 | pass | 100 | 0.5 | 2.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1559c4c2-a940-45b1-90dc-c0cd82b23388) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `package.json overrides block contained 'npm:dry-uninstall@0.3.0' which npm 9.2.0 rejected as invalid comparator`

Attempt 2:

- 0.2 min: `npm install failed due to invalid semver comparator in overrides: 'npm:dry-uninstall@0.3.0'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
