# vectorcraft

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/storytold/vectorcraft, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/vectorcraft

## Pinned environment

- Project commit: `b61089e5c6b66ed1a04066c9a9bc6e070121c2bf`
- Test commit: `b61089e5c6b66ed1a04066c9a9bc6e070121c2bf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 72.6 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 73.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/92b96de6-69f5-4aa7-9985-72358b111b98) |
| 2 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5141d76b-cdcd-497c-8c58-d1c713667f79) |
| 3 | pass | 100 | 71 | 72.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4dd292b2-c848-47ba-ae24-b4be36afca40) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `Timing test layout_10k_area_text_is_fast failed in container: 10ms budget too tight for constrained CPU (20.9ms actual)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
