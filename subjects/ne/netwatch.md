# netwatch

**Verdict: runs.** Argusic Score 95.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/matthart1983/netwatch, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/netwatch

## Pinned environment

- Project commit: `ee7d217438f414fc9eada43190312857834997c7`
- Test commit: `ee7d217438f414fc9eada43190312857834997c7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 11.6 to 28 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 96 | 18 | 23 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/5d541986-7235-41cf-8afe-2210ee1d336e) |
| 2 | pass | 100 | 12 | 11.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/d5cad77f-4115-4050-8f61-d88b26a1aa17) |
| 3 | pass | 90 | 2.5 | 28 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/452a99d6-ca1c-4abe-9157-fa984244cef7) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `cargo/rustc not found in container`
- 4 min: `link failed: rust-lld unable to find library -lpcap (no libpcap / no root)`
- 6 min: `runtime/loader error: libpcap.so.0.8 missing; then libibverbs.so.1 and libnl missing (static lib had RDMA symbols)`
- 4 min: `2 conn_view_tests failed asserting selection_bg; container sets NO_COLOR=1 so monochrome::strip resets backgrounds`
- 2 min: `2 collector tests panicked binding ::1: Cannot assign requested address (code 99)`

Attempt 2:

- 6 min: `libpcap-dev not available as system package (no root)`
- 3 min: `system lld not found; rustc uses its bundled lld which couldn't find libpcap when building the binary`
- 3 min: `4 test failures in environment-specific areas (2 IPv6 bind failures since container has no IPv6 loopback; 2 conn_view_tests TUI rendering failures in headless terminal)`

Attempt 3:

- 2.5 min: `libpcap headers and static/shared libraries missing (pcap crate build dependency)`
- 15 min: `5 test failures: 2 conn_view_tests (last_area=Rect::default() causes zero-height table layout), 2 IPv6 tests (container has IPv6 disabled), 1 Landlock test (kernel ABI 4 lacks fast_open/autobind)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
