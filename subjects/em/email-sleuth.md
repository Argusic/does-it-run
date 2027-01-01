# email-sleuth

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/buyukakyuz/email-sleuth, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/email-sleuth

## Pinned environment

- Project commit: `273ff38b17a13156c6e2918f8a0f9b70ce6f7bd2`
- Test commit: `273ff38b17a13156c6e2918f8a0f9b70ce6f7bd2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 5.3 to 6.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2.3 | 6.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f94137b1-3630-4e63-aa37-71b534b4228c) |
| 2 | pass | 100 | 3.5 | 5.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5a1bc4f1-e371-4ce3-ad8c-265491beabca) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
