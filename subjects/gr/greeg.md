# greeg

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/thiagodmont/greeg, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/greeg

## Pinned environment

- Project commit: `bdeda6fce7cfd8038f35214abec300674c610805`
- Test commit: `bdeda6fce7cfd8038f35214abec300674c610805`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.3 to 7.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 6.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/cdd3e816-a961-4ab0-8f6d-8eae1724c092) |
| 2 | pass | 100 | 3 | 7.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/929fa442-22fe-479d-a79c-85e106d8f156) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `rustc/cargo not found in environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
