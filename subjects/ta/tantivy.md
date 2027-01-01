# tantivy

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/quickwit-oss/tantivy, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/tantivy

## Pinned environment

- Project commit: `6182c6062f4d4e88a47564a463a197f337e0734f`
- Test commit: `6182c6062f4d4e88a47564a463a197f337e0734f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.9 to 17.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.7 | 5.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d70aa51a-fe6f-423a-907c-c609bb062add) |
| 2 | pass | 100 | 10 | 10.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/659c0d09-b800-404d-ab82-b1edf1d2874a) |
| 3 | pass | 100 | 17.2 | 17.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4b7c537f-8496-4bd7-8bab-e4d71c850c5b) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `No Rust toolchain (rustc/cargo) present in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
