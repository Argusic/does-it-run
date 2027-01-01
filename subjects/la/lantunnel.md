# lantunnel

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lantunnel/lantunnel, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/lantunnel

## Pinned environment

- Project commit: `1c23674aa85cf58f3350aa20f64cbd5b8ba70016`
- Test commit: `1c23674aa85cf58f3350aa20f64cbd5b8ba70016`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 8.1 to 18 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 38 | 18 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/232d8455-fab0-4add-bede-0dcc28421f75) |
| 2 | pass | 100 | 4 | 8.1 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e523d8df-308d-4dbf-8c27-e17a1929b292) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `protoc (protobuf compiler) not found in container , required for tonic/prost build script`
- 2 min: `10 lantunnel-gateway unit tests failed because /tmp is world-writable (mode drwxrwxrwt) , ancestor permission check requires mode & 0o022 == 0`
- `1 tp-client integration test (authenticated_peerlink_full_sync_publishes_remote_runtime_and_local_placement) needs a physical NIC with RFC1918 address , Docker container has only virtual eth0`
- `Tauri/GTK client apps require libwebkit2gtk which is not installed and can't be installed without root`

Attempt 2:

- 0.5 min: `Rust toolchain not installed (no rustc or cargo)`
- 1 min: `protoc (protobuf compiler) missing; prost-build build script failed`
- 1 min: `10 lantunnel-gateway tests failed: 'path ancestor is writable or owned by an untrusted user: /tmp'`
- `tp-client test authenticated_peerlink_full_sync requires a live physical RFC1918 LAN`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
