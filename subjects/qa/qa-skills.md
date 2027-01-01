# qa-skills

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/petrkindlmann/qa-skills, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/qa-skills

## Pinned environment

- Project commit: `62434253c2592f27b494609c27f224939c86346d`
- Test commit: `62434253c2592f27b494609c27f224939c86346d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.2 to 16.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.6 | 3.2 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/ed712aee-7115-4fa1-8461-8bb153d6bcb3) |
| 2 | pass | 100 | 3 | 16.2 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/32d40f93-0489-4995-a14a-ea5beab359fa) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `System Node v18 (project requires >=24)`
- 0.3 min: `Playwright browser not installed`

Attempt 2:

- 2 min: `System Node.js is v18.19.1 but project requires >=24.0.0`
- 0.5 min: `pip install blocked by PEP 668 system package guard`
- 1 min: `Playwright browsers not installed on first run`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
