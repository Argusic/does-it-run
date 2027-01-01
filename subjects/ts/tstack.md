# tstack

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/t3dotgg/tstack, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/tstack

## Pinned environment

- Project commit: `11e37a74d0a6868c121cd0910ab2b3bd9873b92a`
- Test commit: `11e37a74d0a6868c121cd0910ab2b3bd9873b92a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 0.9 to 18.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.1 | 18.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8ebbda36-4bb5-4486-b187-9463e4fee793) |
| 2 | pass with mocks | 92 | 1 | 0.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6c51182c-c7bd-4469-ba99-3b69bedeb4f2) |
| 3 | pass with mocks | 92 | 0.5 | 4.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/11faea38-7a0b-46ce-8bcb-6772349845fe) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `gh (GitHub CLI) not installed in container; needed by pr-wait script and skills`
- 0.5 min: `gh requires GitHub authentication; no credentials available in container`

Attempt 3:

- 2 min: `GitHub CLI (gh) not installed in container. pr-wait script requires gh for all real GitHub operations.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
