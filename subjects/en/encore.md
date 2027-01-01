# encore

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/encoredev/encore, licensed MPL-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/encore

## Pinned environment

- Project commit: `13dfbf46f2621dc9456458b735cb2a5f0db15e6a`
- Test commit: `13dfbf46f2621dc9456458b735cb2a5f0db15e6a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 22.3 to 45.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 45.1 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2087668e-ea6a-4aec-9fd8-e0b6380a963c) |
| 2 | pass | 100 | 31 | 25.2 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/410a93d2-e2e9-46c1-bf6b-3b1700c076db) |
| 3 | pass | 100 | 23 | 22.3 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a91d9142-d88e-4be7-ab43-98f7e6606e5b) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `Missing libclang for Rust bindgen crate; LLVM 18 requires libtinfo.so.5 which is absent`
- 3 min: `Missing protoc for Rust prost-build crate`
- 5 min: `Rust bindgen can't find stddef.h via LLVM 17's clang`
- `Go test pkg/clientgen fails: whitespace (tab vs space) diffs in generated Go client code golden files`
- `Go test v2/compiler/build fails: runtime.exitEncoreG / runtime.startEncoreG relocation targets not defined`

Attempt 2:

- 2 min: `Go and Rust toolchains were absent`
- 1 min: `The encore-go checksum file used the asset name linux_x86-64.tar.gz, so checksum verification against encore-go.tar.gz found no file`
- 3 min: `encore run timed out dialing the daemon after a separately started foreground daemon raced on ports and the SQLite management database`
- 5 min: `pkg/clientgen failed because tsparser-encore was not on PATH`
- 8 min: `tsparser-encore build failed because protoc, libclang, libLLVM, and C headers were missing`

Attempt 3:

- 3 min: `Go binary not found in container`
- 2 min: `pkg/clientgen and pkg/metascrub tests failed: ENCORE_RUNTIMES_PATH and ENCORE_GOROOT not set`
- 5 min: `v2 tests failed: go 1.23.4 base version incompatible with module go 1.25.0 requirement (GOTOOLCHAIN=local in build.go)`
- `tsparser-encore binary not found - required for TypeScript client generation tests`
- `Encore-custom Go runtime (encore-go) not available - required for maingen linking tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
