# figcraft

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/storytold/figcraft, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/figcraft

## Pinned environment

- Project commit: `90054a89c4ca8a96db6e3a26cd3af3a475eaa2d7`
- Test commit: `90054a89c4ca8a96db6e3a26cd3af3a475eaa2d7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 21.9 to 51.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 36.7 | 0 | 0 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/cecfcf47-d01b-4d72-857c-c5ed27054d16) |
| 2 | pass | 100 | 49 | 51.5 | 2 | 2 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/2f210d52-c8c0-48bc-860d-1ab3c8c737d4) |
| 3 | pass | 100 | 4 | 21.9 | 0 | 0 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/be3465e0-04da-4780-8ee9-40507fdbf994) |

## What was observed on a clean machine

Attempt 2:

- 16 min: `No Rust toolchain installed`
- 2 min: `Clippy lint: unused ExitCode in 3 test calls`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
