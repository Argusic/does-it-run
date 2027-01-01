# ai-design-skills

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/elayadesign/ai-design-skills, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/ai-design-skills

## Pinned environment

- Project commit: `4fdcdd52f15eda09da1257c303c860c13e0c879f`
- Test commit: `4fdcdd52f15eda09da1257c303c860c13e0c879f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 0.6 to 2.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.3 | 2.8 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0e6462d6-c431-42f7-931f-68333f55c00c) |
| 2 | pass | 100 | 2.1 | 0.7 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a3ad7724-f7ca-4447-85b0-70217485d5a1) |
| 3 | pass | 100 | 0.07 | 0.6 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e0d00903-4cfc-4dd9-906e-0f71ba75b6da) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `npx skills CLI (v1.9.0) requires Node.js >=22.20.0; system has v18.19.1`
- 0.3 min: `pip install fails due to PEP 668 externally-managed-environment`

Attempt 2:

- 0.1 min: `'python' command not found, need 'python3'`
- 1.9 min: `No module named 'yaml' (PyYAML 6.0.3 missing)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
