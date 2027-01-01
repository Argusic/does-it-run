# rmpc

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mierak/rmpc, licensed BSD-3-Clause, written in Rust.

Evidence and recordings: https://argusic.com/subject/rmpc

## Pinned environment

- Project commit: `f677f677101ba95e6c0ace0617924608fd82a973`
- Test commit: `f677f677101ba95e6c0ace0617924608fd82a973`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 4 to 18.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 18.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/20a7cd2a-c003-48fb-ad9f-be7602124728) |
| 2 | pass | 100 | 2.5 | 4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/bc10a071-a48f-4bbf-b606-b9a3775d1126) |
| 3 | pass with mocks | 92 | 6 | 8.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0baabf1a-d452-4944-9303-344a113124a7) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
