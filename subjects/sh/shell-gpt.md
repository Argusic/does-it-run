# shell_gpt

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/TheR1D/shell_gpt, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/shell-gpt

## Pinned environment

- Project commit: `a082bd5327ce0c4ef5a0284d9060e833be9444a6`
- Test commit: `a082bd5327ce0c4ef5a0284d9060e833be9444a6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 3.1 to 8.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 8.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/7d05128a-ebe5-4ccb-a64e-676cbd2821e5) |
| 2 | pass with mocks | 92 | 0.3 | 3.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/563608cb-570f-4f45-8253-449887171885) |
| 3 | pass with mocks | 92 | 0.5 | 3.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/44564db0-68d0-41ab-9d6e-2456b23c1f64) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `Config module fails at module load when no config file or API key exists: 'getpass()' prompts for API key on import, and 'Config.get()' uses 'if not value:' which treats float 0.0 (DEFAULT_TEMPERATURE) as falsy, raising 'Missing config key'`

Attempt 2:

- 0.1 min: `System-level pip install blocked by externally-managed-environment (PEP 668)`
- 0.05 min: `Config.get() raises UsageError on missing keys, hitting DEFAULT_TEMPERATURE at import time`

Attempt 3:

- 0.1 min: `Config module prompted for API key during import in non-interactive test environment`
- 0.3 min: `typer.prompt() with click.types.Choice crashed due to typer 0.29.5 coercion bug (assert isinstance(annotation, type) failed on Choice instance)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
