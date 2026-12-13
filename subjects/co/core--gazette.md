# core

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gazette/core, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/run/5b2aee7a-ada5-4cfd-ab84-1b144063b958

## Pinned environment

- Project commit: `fc6a39822be652c67b13842b9cd760e80d7d6731`
- Test commit: `fc6a39822be652c67b13842b9cd760e80d7d6731`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 14.3 to 37 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 35 | 37 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/5b2aee7a-ada5-4cfd-ab84-1b144063b958) |
| 2 | pass | 100 | 14 | 14.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/cb39ed68-cf85-46a8-9bac-172f2b325137) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `go: not found (no Go toolchain in container)`
- 2 min: `exec: 'etcd': executable file not found in $PATH (tests spawn real etcd)`
- 15 min: `consumer/store-rocksdb and consumer/store-sqlite (and examples) fail: rocksdb/c.h: No such file or directory; pinned jgraettinger/gorocksdb C API no longer matches current RocksDB headers`
- 8 min: `libsqlite3.a static link undefined references to libm symbols (log/sin/sqrt etc)`

Attempt 2:

- 1 min: `Go not installed in container`
- 3 min: `RocksDB C header rocksdb/c.h not found (gorocksdb CGo dependency)`
- 2 min: `Undefined gflags symbols during store-rocksdb test linking`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
