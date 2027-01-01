# sealeap-amazon-skills

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/xjli360/sealeap-amazon-skills, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/sealeap-amazon-skills

## Pinned environment

- Project commit: `497d4b8eebb484edbcdb481143a88392e963612b`
- Test commit: `497d4b8eebb484edbcdb481143a88392e963612b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.9 to 4.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 4.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/245cbb67-141f-4a99-98f3-88b4c69fe7ae) |
| 2 | pass | 100 | 0 | 2.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9df7e07c-2c3d-43a4-b1fd-69351c7c75dd) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `jsonschema Python module not installed in container, so mcp_research.py --schema-file/--call schema validation failed ('Schema validation requires jsonschema >= 4.18')`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
