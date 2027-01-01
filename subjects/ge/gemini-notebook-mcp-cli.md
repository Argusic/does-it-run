# gemini-notebook-mcp-cli

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jacob-bd/gemini-notebook-mcp-cli, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/gemini-notebook-mcp-cli

## Pinned environment

- Project commit: `a7ace144d70f9a150e0951198d7014519cc6e970`
- Test commit: `a7ace144d70f9a150e0951198d7014519cc6e970`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 4.7 to 8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/beb42fc7-0526-485e-905b-1463dc9f559f) |
| 2 | pass with mocks | 92 | 1 | 7.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8b33073a-0bce-4147-bac0-64ea5e7ee4c1) |
| 3 | pass with mocks | 92 | 0.5 | 4.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/28d2aeda-94fa-4135-a6fe-961dcc675fb1) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `test_login_force_bypasses_saved_profile_validation failed exit 1: select_auth_backend() returned None in container without Chrome`
- 2 min: `test_login_clear_bypasses_valid_saved_profile failed exit 1: same root cause`

Attempt 2:

- 8 min: `Two login CLI tests (test_login_force_bypasses_saved_profile_validation, test_login_clear_bypasses_valid_saved_profile) failed because select_auth_backend() returned None in a container without Chrome, causing the fallback path to raise an`

Attempt 3:

- 5 min: `test_login.py::test_login_force_bypasses_saved_profile_validation and test_login_clear_bypasses_valid_saved_profile failed with exit code 1`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
