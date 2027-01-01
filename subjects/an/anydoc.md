# anydoc

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/firecrawl/anydoc, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/anydoc

## Pinned environment

- Project commit: `261fc257d17c3eab0f673be31c408fd9fdc2171a`
- Test commit: `261fc257d17c3eab0f673be31c408fd9fdc2171a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.7 to 8.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 16 | 8.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5115706f-b629-4600-9415-61731cac32ba) |
| 2 | pass | 100 | 6 | 5.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5f0f1ddc-18ab-45d7-a29d-81e9913348c7) |
| 3 | pass | 100 | 6 | 6.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/4351abe5-0bab-45ee-9ee1-cec51b9c806e) |

## What was observed on a clean machine

Attempt 3:

- 0.5 min: `Node.js v18.19.1 is too old for napi-rs (requires Node 20+); cannot build or test Node.js native bindings`
- 1 min: `pip3 install maturin blocked by PEP 668 on system Python`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
