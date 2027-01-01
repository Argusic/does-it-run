# ecapture

**Verdict: runs with mocks.** Argusic Score 74 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gojue/ecapture, licensed Apache-2.0, written in C.

Evidence and recordings: https://argusic.com/subject/ecapture

## Pinned environment

- Project commit: `08b25bab76fc478f83a7c1051d3c91cc8d0ac379`
- Test commit: `08b25bab76fc478f83a7c1051d3c91cc8d0ac379`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 18.5 to 26.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 17 | 20 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/389e1113-bfe5-47c9-b90a-2a48ed50434d) |
| 2 | fail | 80 | 26 | 26.2 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/d09dfc49-ebdd-48a2-aec0-af22fc305863) |
| 3 | pass with mocks | 92 | 20 | 18.5 | 3 | 3 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/bcb80d6b-46b4-4b2d-9d32-04bdc25a3e40) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go toolchain not installed`
- `clang/llc/bpftool missing , eBPF C compilation impossible`
- `flex/lex missing , libpcap static library cannot be built`
- `3 MySQL tests fail because /usr/sbin/mysqld doesn't exist on this host , pre-existing test fixture issue`

Attempt 2:

- 3 min: `Missing Go toolchain (go 1.26+ required)`
- 2 min: `Missing LLVM/Clang 9+ and llc (eBPF compilation)`
- 1 min: `Missing bpftool (eBPF BTF dump)`
- 3 min: `Missing libpcap build deps: flex, bison, m4, libsigsegv`
- 1 min: `bison m4 subprocess failed at runtime without BISON_PKGDATADIR and M4 env vars`
- `file command not found (make post-build check fails with exit 127)`

Attempt 3:

- 5 min: `TestConfig_ValidateNetworkInterface in gotls failed: bonding_masters pseudo-interface lacks IP addresses`
- 5 min: `TestConfig_Validate and TestProbe_Initialize in mysql failed: hardcoded /usr/sbin/mysqld does not exist`
- 8 min: `make all fails: clang with BPF target missing; kernel headers missing`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
