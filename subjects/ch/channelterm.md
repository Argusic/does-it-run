# ChannelTerm

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/akira-init1/ChannelTerm, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/channelterm

## Pinned environment

- Project commit: `43456c25f6b8b35bd5315ee60e30f943bba25785`
- Test commit: `43456c25f6b8b35bd5315ee60e30f943bba25785`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 4 to 4.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2.5 | 4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/908a61a3-6c16-46df-8e7c-4ebad4c6e9ac) |
| 2 | pass | 100 | 5.82 | 4.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3710ae84-61d6-4ffe-a671-b79bb3c5c7d1) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
