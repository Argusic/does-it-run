# scrapy-redis

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rmax/scrapy-redis, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/scrapy-redis

## Pinned environment

- Project commit: `b4f333aec34e88bdd6cb7f563635c49f1b5fb122`
- Test commit: `b4f333aec34e88bdd6cb7f563635c49f1b5fb122`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 2.1 to 9.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 9.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/14c0272e-6150-49e6-b641-0a0bc8d52e94) |
| 2 | pass with mocks | 92 | 2 | 2.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/2939d075-39f1-483b-8475-64623bc86cda) |
| 3 | pass | 100 | 8 | 4.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8e07c8ca-9eab-49b9-8fa3-07dd21612838) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Redis server not available in container , no system packages can be installed and no sudo access`

Attempt 3:

- 1 min: `pip install failed due to externally-managed-environment (PEP 668)`
- 2 min: `Redis server binary not found in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
