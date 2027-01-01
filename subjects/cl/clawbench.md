# ClawBench

**Verdict: runs with mocks.** Argusic Score 76 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/TIGER-AI-Lab/ClawBench, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/clawbench

## Pinned environment

- Project commit: `187cd252bc60af8ac3a2c98a87c9316e49a5ac75`
- Test commit: `187cd252bc60af8ac3a2c98a87c9316e49a5ac75`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 1.1 to 2.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 72 | 7 | 2.6 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1f237645-aba3-4d16-9538-b7bfb94ef378) |
| 2 | fail | 80 | 1.2 | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/67f2d0ff-c210-4e87-8371-384f3afa97d9) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `One test (test_batch_stays_importable_without_a_container_engine) shows non-deterministic ordering sensitivity , fails when run in isolation after other host_timeout tests but passes in full suite run. Not a code defect, test isolation edge`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
