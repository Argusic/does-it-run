# NemoClaw

**Verdict: runs.** Argusic Score 90.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/NVIDIA/NemoClaw, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/nemoclaw

## Pinned environment

- Project commit: `0cc138813fca6763f842a142bd2e5840e8259ece`
- Test commit: `0cc138813fca6763f842a142bd2e5840e8259ece`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services, no run possible
- Valid runs: 3; wall time 18.8 to 28.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 23.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f309d493-b0d3-4509-a6eb-3605ffd6fbe0) |
| 2 | pass with mocks | 92 | 10 | 18.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4899ab33-33be-4df2-8fbc-c90993ceb3fa) |
| 3 | fail | 80 | 20 | 28.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e87bb91a-8f94-43f9-b582-d9442d97a770) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
