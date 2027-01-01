# oil-ui

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/oil-oil/oil-ui, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/oil-ui

## Pinned environment

- Project commit: `456e6cf29db8a19c5d709aaedd8f11e5b03448c0`
- Test commit: `456e6cf29db8a19c5d709aaedd8f11e5b03448c0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 9.8 to 11.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 0 | 10 | 2 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b267340b-db11-4a02-937a-09e678085798) |
| 2 | pass | 100 | 0.5 | 11.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/865f4643-4a0d-4b3e-8746-cd8a8daa9777) |
| 3 | pass | 100 | 0 | 9.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/bb101c6c-1801-456d-9516-2bbf098dea9e) |

## What was observed on a clean machine

Attempt 1:

- `test_prep_image tests Windows-specific path conversion on Linux and fails`
- `No local Chrome/Chromium - 8+ tests skipped across test_build_explorer and test_shoot`

Attempt 2:

- 5 min: `tests/test_prep_image.py: test_parse_args_and_windows_file_url fails on Node 18 because pathToFileURL with {windows: true} option requires Node >= 20`
- `Container has Node v18.19.1 but scripts require Node 22+ for full functionality`

Attempt 3:

- 5 min: `test_parse_args_and_windows_file_url failed: pathToFileURL with windows option produces incorrect file:// URLs on Node.js < 20 when running on Linux`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
