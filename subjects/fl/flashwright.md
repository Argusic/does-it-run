# flashwright

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/xcodebeast/flashwright, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/flashwright

## Pinned environment

- Project commit: `d89d37b91d9cac8d40732307d445f4156f8a0039`
- Test commit: `d89d37b91d9cac8d40732307d445f4156f8a0039`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.7 to 2.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 2.7 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/ff7699c3-1b2f-453c-8e7d-9e07fbf96b50) |
| 2 | pass | 100 | 0.5 | 2.9 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/96b6d529-8b03-43ba-805d-0e23e9ee1de7) |

## What was observed on a clean machine

Attempt 2:

- 0.25 min: `System Node.js is v18.19.1 but project requires >=22.18.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
