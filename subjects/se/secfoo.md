# secfoo

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/secfoo-com/secfoo, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/secfoo

## Pinned environment

- Project commit: `55e1895b76c966174416d91f8a70b2a8ee4b38aa`
- Test commit: `55e1895b76c966174416d91f8a70b2a8ee4b38aa`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6 to 41.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.5 | 6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/b70e1bef-8a60-40e3-9aac-283a12d764f0) |
| 2 | pass | 100 | 4.5 | 41.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/055031b6-f8b7-46fd-a2b8-a9833587a646) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `test_architecture_activity_page_shows_diagram_and_verdict failed because mermaid.min.js vendored asset was missing; template fell back to raw source without 'class="mermaid"'`

Attempt 2:

- 15 min: `SQLite lock contention when certain web/report test files sharing DB_PATH are collected together by pytest`
- `Some large test files (test_runner.py, test_adversarial_eval.py) timed out when batched with other tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
