# professional-programming

**Verdict: could not verify.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/charlax/professional-programming, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/professional-programming

## Pinned environment

- Project commit: `c482301495112980792614b4089aa0624ba6e51e`
- Test commit: `c482301495112980792614b4089aa0624ba6e51e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 3; wall time 2.8 to 10.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 5 | 10.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f40373f4-91ae-48bd-b4b4-73d9ae59e881) |
| 2 | fail | 20 | 0 | 3.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/fadf65ad-2054-4264-a9fa-1b7589117cec) |
| 3 | fail | 80 | 3.2 | 2.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/10e03e0d-d3be-435f-a6e2-fea6e03830e0) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `pre-commit hook 'black' (rev 19.3b0) failed with ImportError: cannot import name '_unicodefun' from 'click'`
- 2 min: `pre-commit hook 'doctoc' (v1.4.0) failed with ENOENT on file with spaces in name`

Attempt 2:

- `Repository is a curated reading list (charlax/professional-programming) with no package manager, build system, test suite, or application to install/launch - purely markdown documentation with 3 illustrative Python scripts`

Attempt 3:

- 0.5 min: `pre-commit black hook failed: rev 19.3b0 incompatible with installed click library (ImportError: cannot import name '_unicodefun')`
- 0.3 min: `pre-commit doctoc hook failed: v1.4.0 cannot handle filenames with spaces (ENOENT on escaped path)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
