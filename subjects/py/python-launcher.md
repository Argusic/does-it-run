# python-launcher

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/brettcannon/python-launcher, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/python-launcher

## Pinned environment

- Project commit: `3c9f207c07d5fed612b04dbf2980f67d40aa24b3`
- Test commit: `3c9f207c07d5fed612b04dbf2980f67d40aa24b3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.8 to 2.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 2.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/33aad2c2-2c0e-4487-8941-bdb2260b2545) |
| 2 | pass | 100 | 1.2 | 1.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b1f996a8-b059-4032-aeb1-c73af88b12cd) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `No Rust toolchain in container (rustc/cargo not found)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
