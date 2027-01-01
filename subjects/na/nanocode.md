# nanocode

**Verdict: runs.** Argusic Score 95.1 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nanocodexyz/nanocode, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/nanocode

## Pinned environment

- Project commit: `7cf552eee843cf9b06a1258b0f3ab511665b9c13`
- Test commit: `7cf552eee843cf9b06a1258b0f3ab511665b9c13`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 23.9 to 32 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 26 | 23.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/1f23529c-4ccf-42bf-ab33-0b7fe97f831b) |
| 2 | pass with mocks | 90.18 | 12 | 32 | 11 | 10 | standard | not yet reviewed | [run](https://argusic.com/run/9a90c7e3-22f1-409c-903d-683b8c22d867) |

## What was observed on a clean machine

Attempt 1:

- `WASM check failed: clang not installed for nanocode-python-capi cross-compilation`
- `Pre-existing test failure: claude_fold_replays_compacting_retained_and_settled_or_spliced_tool_rounds panics with 'Stopped'`

Attempt 2:

- 1 min: `rustc and cargo were not installed`
- 5 min: `sh ./install exited 0 but installed nanocode 0.7.0 while the source tree is 1.0.0; nc sessions printed an empty list`
- `NANOCODE_NO_TEMPO_TOOLS=1 was rejected because the option accepts true/false`
- 1 min: `scripts/check --plan failed because git diff HEAD~1 has no parent in this single-commit clone`
- 4 min: `wire_parity then failed on 7/7 seeds because the exec description lacked the upstream 'Runs raw JavaScript -- no Node...' sentence`
- 1 min: `check-wasm failed because the wasm32-unknown-unknown standard library was absent`
- 2 min: `check-wasm then failed building nanocode-python-capi because clang was not found`
- `nanocode-sim --scenario memory ran over 11 minutes without output`
- `/bin/sh has no time command`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
