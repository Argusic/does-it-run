# tokenfold

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/snchimata/tokenfold, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/tokenfold

## Pinned environment

- Project commit: `4941dcee486f75bcfcb89ff7bab4f718b5f34492`
- Test commit: `4941dcee486f75bcfcb89ff7bab4f718b5f34492`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.8 to 11.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 6.8 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/fe886217-b9ce-4d41-b709-d3de588a4d06) |
| 2 | pass | 92 | 10 | 11.8 | 5 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/f079259b-c551-4652-a7ea-c764c9bcd405) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Missing system package libpython3.12-dev prevents tokenfold-py linking in workspace build`
- 1 min: `python command not in PATH , bootstrap_venv test failed`
- 5 min: `npm tests require Node >=22 but Node 18.19.1 is installed`
- `Python test test_installed_precise_typing_fixtures needs pyright which is not installed`

Attempt 2:

- 1 min: `rustup not installed`
- 1 min: `python binary not found (only python3)`
- 5 min: `libpython3.12.so missing for tokenfold-py crate linking`
- 2 min: `pyright not installed for Python typing tests`
- 1 min: `Node.js v18 too old (package requires >=22)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
