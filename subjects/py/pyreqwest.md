# pyreqwest

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MarkusSintonen/pyreqwest, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/pyreqwest

## Pinned environment

- Project commit: `e2f77ec907a6240704d8cb90f36e233dc7b94781`
- Test commit: `e2f77ec907a6240704d8cb90f36e233dc7b94781`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 6.6 to 25.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 25.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/91300496-1ea1-4dc6-927c-85705ffade62) |
| 2 | pass with mocks | 92 | 7 | 6.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/20da9bfc-edd0-46aa-8f54-860ef98d61c8) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `uv not on PATH for maturin develop step`
- 1 min: `test_examples.py requires Docker with go-httpbin image`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
