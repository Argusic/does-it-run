# impeccable

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pbakaus/impeccable, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/impeccable

## Pinned environment

- Project commit: `e103efe779e2dd01274dabae83531fef00bf2563`
- Test commit: `e103efe779e2dd01274dabae83531fef00bf2563`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 11.1 to 27.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 22.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/56f04504-d5e3-4ea5-b8d1-19ac89673e95) |
| 2 | pass | 100 | 32 | 11.1 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/3854d9b9-a4f4-4bd0-bc31-d824d709dc13) |
| 3 | pass | 100 | 25 | 27.3 | 10 | 10 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/c542a3ca-7c3a-45dc-80d4-e6a677e2ca7a) |

## What was observed on a clean machine

Attempt 2:

- 12 min: `No Rust toolchain installed`
- 1 min: `No Bun installed (npm install -g bun needed write to /usr/local, retried with --prefix=$HOME/.local)`
- 1 min: `Node.js v18.19.1 below project minimum 22.18.0, --test-timeout flag unavailable`
- `component_capture Rust test fails: No Chrome/Chromium installation found for browser component review`
- `2 oracle corpus tests fail (live-poll-connection-refused): need a live server listening on expected port`

Attempt 3:

- 2 min: `Node.js 18.19.1 is below the required >=22.18.0`
- 2 min: `Bun not found`
- 3 min: `Rust/Cargo not found`
- 1 min: `unzip not available for bun install`
- 2 min: `cargo test component_capture fails: No Chrome/Chromium found`
- 2 min: `cargo test component_capture fails: No usable sandbox`
- 3 min: `cargo test component_capture fails: Primary fonts unavailable (Arial not installed)`
- 2 min: `bun test component-review-bundle fails: built JS differs from committed asset`
- 2 min: `cargo test agent_target fails: IMPECCABLE_BROWSER env var overrides test's mock browser`
- `oracle tests: 2 cases fail (live-poll-connection-refused, live-poll-reply-connection-refused)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
