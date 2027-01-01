# long-run-agent

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/hotjp/long-run-agent, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/long-run-agent

## Pinned environment

- Project commit: `f6fb0d8866c739fb696d04ceac1dbdee6683b4bb`
- Test commit: `f6fb0d8866c739fb696d04ceac1dbdee6683b4bb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.3 to 2.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 2.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/9bd62747-aafc-4fa7-8dc2-64092de221b6) |
| 2 | pass | 100 | 2 | 2.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/258c48ad-925b-460c-9960-d803ef7d4a2a) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `CURRENT_VERSION in lra/config.py was 5.6.0 but pyproject.toml declares 5.6.1, causing test_pyproject_version_is_the_single_source_of_truth to fail`
- 1 min: `CLI tests (test_force_next_stage_cli, test_skip_cancel_recall_cli) failed because lra command not on PATH`
- 1 min: `test_gate_evaluator_command_gate failed because pytest not on PATH in subprocess`

Attempt 2:

- 2 min: `PEP 668 externally-managed-environment blocked system-wide pip install`
- 1 min: `Version mismatch: config.py had 5.6.0, pyproject.toml has 5.6.1`
- 1 min: `CLI integration tests failed because lra/pytest not on PATH in subprocess calls`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
