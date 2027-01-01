# ai-java-workflow

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Lanqiao-Luca/ai-java-workflow, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/ai-java-workflow

## Pinned environment

- Project commit: `7bff19b23af64f7a5c5bb79e80fffd0c83cbc5d3`
- Test commit: `7bff19b23af64f7a5c5bb79e80fffd0c83cbc5d3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.3 to 5.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 0 | 5.2 | 1 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c5d86f3f-b793-4147-b084-7f54478849b5) |
| 2 | pass | 100 | 0 | 1.3 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c8fe2254-e9e2-4856-8283-55bcb577afa9) |

## What was observed on a clean machine

Attempt 1:

- `24 infrastructure-related test errors: 11 BuildExecution tests require macOS sandbox (tools.execution.runtime: UNSUPPORTED_SANDBOX), 13 DockerKernel tests require Docker daemon (config not loaded)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
