# sandstorm

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/deeplethe/sandstorm, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/sandstorm

## Pinned environment

- Project commit: `d27ab7c452126e3b34987b84d3c72cb41fc3fd16`
- Test commit: `d27ab7c452126e3b34987b84d3c72cb41fc3fd16`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 8.5 to 11.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 11.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f3a4b2b6-ca08-49f6-9948-e835f1461b9c) |
| 2 | pass | 100 | 28 | 11.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/1e20d91c-f3f6-4fdd-9170-3cdcc599cb8c) |
| 3 | pass | 100 | 2.5 | 8.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/97318f82-3c58-441e-a279-cb77641e70e7) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `zstd not installed: 3 tests failed (crates/sandstorm-core/src/node/detach_tests.rs)`
- 1 min: `/run/sandstorm/ not writable: node mode failed to create /run/sandstorm/gateway-ports and /run/sandstorm/veth`
- 3 min: `iptables and ip not found: node backend failed with 'No such file or directory'`

Attempt 2:

- 3 min: `container had no Rust toolchain (cargo/rustc missing)`
- 2 min: `container had Node 18 but the project needs Node >=20/22 (README says 22.12+)`
- 5 min: `3 cargo unit tests failed: 'starting zstd to archive layer: No such file or directory' (detach_tests)`
- 4 min: `serve --master --node refuses with 'creating /run/sandstorm/gateway-ports: Permission denied' (hard-coded root-only path)`

Attempt 3:

- 0.5 min: `rustup not installed - required for Rust compilation`
- 0.8 min: `PORT_CLAIMS hardcoded to /run/sandstorm/gateway-ports which requires root`
- 1.2 min: `zstd binary not on PATH - 3 unit tests failed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
