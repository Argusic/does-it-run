# The-Dalcom-Skills

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gosuda/The-Dalcom-Skills, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/the-dalcom-skills

## Pinned environment

- Project commit: `ccb168b82de2af4b7aea836cce34a74ba4b1e89e`
- Test commit: `ccb168b82de2af4b7aea836cce34a74ba4b1e89e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.4 to 2.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 33 | 2.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/a83b2918-a1e7-4ce3-80f9-e9682fca6cc5) |
| 2 | pass | 100 | 5 | 2.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/025a0ff8-e859-4458-b5ee-4f99b12d6ec2) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `prek (just-runner for pre-commit hooks) not installed on the system; installed via python3 venv`
- 1 min: `just command runner not found; used prek directly`
- 1 min: `gh (GitHub CLI) not found; cannot run gh skill publish --dry-run for just verify`

Attempt 2:

- 1 min: `pre-commit hook 'check-voice-self-test' requires python3.9 but only python3.12 is available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
