# code2prompt

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mufeedvh/code2prompt, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/code2prompt

## Pinned environment

- Project commit: `ab4fa06f6fdb9d65c6e713480ba149f8c3fca489`
- Test commit: `ab4fa06f6fdb9d65c6e713480ba149f8c3fca489`
- Worker image digests: `sha256:4c3d41857be3a23db294bd830ae20afa2e3aa328c9b1acf1b30add6628aa2c66`, `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 9.7 to 42.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 42.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/664946d4-9c4d-4636-b020-ab75160a6739) |
| 1 | pass | 100 | 3 | 9.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/dc657f8f-15e6-4a6e-809f-f457213c2b96) |
| 2 | timeout | none | n/a | 42 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c034a3fc-9e10-4dba-b9f0-e66bc8e14653) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
