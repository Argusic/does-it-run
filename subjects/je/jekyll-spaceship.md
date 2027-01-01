# jekyll-spaceship

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jeffreytse/jekyll-spaceship, licensed MIT, written in Ruby.

Evidence and recordings: https://argusic.com/subject/jekyll-spaceship

## Pinned environment

- Project commit: `46c04b770cc7703bb588408a6e452a1e357ebb4c`
- Test commit: `46c04b770cc7703bb588408a6e452a1e357ebb4c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.3 to 16.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 16.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/3af2502d-335a-4bb0-b047-e9f7ebd83ec5) |
| 2 | pass | 100 | 13.5 | 13.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b9abc868-4bf5-4b0b-b8ef-b12f3b874d84) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `Ruby not installed in container`
- 5 min: `Missing development headers: zlib1g-dev, libyaml-dev, libffi-dev`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
