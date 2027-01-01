# gpt-instruct

**Verdict: runs with mocks.** Argusic Score 68 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MDX-Tom/gpt-instruct, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/gpt-instruct

## Pinned environment

- Project commit: `0ad8ec58e1989f4a058e01ce4e15cf226e8067bf`
- Test commit: `0ad8ec58e1989f4a058e01ce4e15cf226e8067bf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 1.7 to 4.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1.2 | 4.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/143ed5cf-583b-42e9-bdd6-6228128e0935) |
| 2 | pass with mocks | 92 | 18 | 3.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/7b8fc787-70a6-436d-a490-6ac946bd6334) |
| 3 | fail | 20 | n/a | 1.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b70ed2cd-24ff-4a50-8a8c-b929aaa490c1) |

## What was observed on a clean machine

Attempt 2:

- `python3 -m unittest discover -s unit-tests -q`
- 1 min: `scripts/*.zip extraction needed a manual loop; Python extractall filter kwarg unsupported`
- 3 min: `run_gpt56_sol_issue_regression.py missing default bank and instructions`
- 1 min: `run_gpt6_astra_project_continuation_probe.py missing /tmp/tests/gpt6_astra_project_continuation_probe.json`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
