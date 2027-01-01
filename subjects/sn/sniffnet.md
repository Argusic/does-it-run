# sniffnet

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/GyulyVGC/sniffnet, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/sniffnet

## Pinned environment

- Project commit: `b444a620a45c0a6a855ebb3e24d912d5a48720a2`
- Test commit: `b444a620a45c0a6a855ebb3e24d912d5a48720a2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 18.8 to 18.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 28 | 18.8 | 5 | 5 | standard | reviewed on 2026-12-31 | [run](https://argusic.com/run/7ad4f3c0-cf59-4d8c-9c87-18c7a0f59d12) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `Missing system development packages: libpcap-dev, libasound2-dev, libfontconfig-dev and their transitive dependencies`
- 3 min: `Linking failed in test mode: rust-lld could not find -lpcap and -lasound`
- 2 min: `Runtime loaded library errors: libibverbs.so.1 and libnl-route-3.so.200 not found at runtime`
- 1 min: `2 latency tests failed: test_measures_ipv4_loopback_latency and test_measures_ipv6_loopback_latency`
- 1 min: `EGL/DRI3 warning when launching GUI`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
