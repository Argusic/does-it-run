# bootstrap

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/twbs/bootstrap, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/bootstrap

## Pinned environment

- Project commit: `1ad03a13b2e7d34cee40289282ddbfe941108d06`
- Test commit: `1ad03a13b2e7d34cee40289282ddbfe941108d06`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 11.2 to 11.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 11.2 | 1 | 1 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/b28db508-132e-46a0-b6d6-fb5f96513e91) |

## What was observed on a clean machine

Attempt 1:

- 7 min: `Node.js 18 on system is too old , project requires >=20.19 (rolldown, chokidar, sass 2.x, astro 7). npm ci works but builds and tests crash.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
