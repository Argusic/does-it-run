# charles-skills

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/LemonFace0309/charles-skills, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/charles-skills

## Pinned environment

- Project commit: `652fcfe0fe68888f950220a572fae3d5e9db1cdb`
- Test commit: `652fcfe0fe68888f950220a572fae3d5e9db1cdb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.4 to 7.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.1 | 2.4 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/60ada57b-b0e6-4bc6-b2f5-fe2aeeb7b2d2) |
| 2 | pass | 100 | 0.5 | 7.3 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/4739e506-e7dd-4ca8-b4ff-278ce7cef1ba) |

## What was observed on a clean machine

Attempt 1:

- 0.1 min: `npx skills requires Node >=22.20.0 but environment has v18.19.1`

Attempt 2:

- 0.5 min: `npx skills (v1.10.1) requires Node >= 22.20.0 but system has v18.19.1`
- 0.3 min: `Python scripts (color.py, shots.py) need numpy, Pillow, requests , not pre-installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
