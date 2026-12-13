# scrapy-redis

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rmax/scrapy-redis, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/scrapy-redis

## Pinned environment

- Project commit: `b4f333aec34e88bdd6cb7f563635c49f1b5fb122`
- Test commit: `b4f333aec34e88bdd6cb7f563635c49f1b5fb122`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 2.1 to 9.1 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 9.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/14c0272e-6150-49e6-b641-0a0bc8d52e94) |
| 2 | pass with mocks | 92 | 2 | 2.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/2939d075-39f1-483b-8475-64623bc86cda) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Redis server not available in container , no system packages can be installed and no sudo access`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
