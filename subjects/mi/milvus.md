# milvus

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/milvus-io/milvus, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/milvus

## Pinned environment

- Project commit: `15fdc95998549f6508c29b14671e2aad37db1ee4`
- Test commit: `15fdc95998549f6508c29b14671e2aad37db1ee4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 22.5 to 43.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 30 | 31.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/5fe1fdd1-7b82-4cb5-9db5-a2f8a02ceeb9) |
| 2 | fail | 20 | 42 | 43.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ffc4e7d2-f189-4c44-a755-22acecd47f57) |
| 3 | fail | 20 | 28 | 22.5 | 9 | 9 | standard | not yet reviewed | [run](https://argusic.com/run/95276e3d-b465-4512-8e3f-4f1c4ed7fdfe) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `Go not found in container`
- 5 min: `PEP 668 blocks system pip for pymilvus and conan install`
- 5 min: `Full C++ source build (make) fails , Conan needs root-installed system packages (libaio, etc.) and 30+ min compile`
- `10 Go packages fail to build: rocksdb, rdkafka, pulsar C libs not in container`
- `10 Go packages fail tests: paramtable/indexparams/tracer/interceptor/lock/nodescheduler/wp panic on mkdir /var/lib/milvus (permission denied); config flakes on etcd port conflict; pulsar needs running server`

Attempt 2:

- 25 min: `C++ build OOM: Conan dependency geos/3.12.0 killed by OOM during compilation in 1GB RAM env`
- `Go binary build requires C++ shared library (libmilvus_core.so) which could not be built`
- 3 min: `9 paramtable tests fail: hardcoded /var/lib/milvus/data not writable (no root)`

Attempt 3:

- 3 min: `Go binary not found in container - installed go-bin 1.26.6 via pip`
- 2 min: `Rust not installed - installed rustup with toolchain 1.92`
- 2 min: `Conan not installed - installed 2.25.1 in Python venv`
- 5 min: `C++ core build fails - Conan packages (rocksdb/6.29.5@milvus/dev, arrow/17.0.0@milvus/dev, etc.) not found in public remotes`
- 3 min: `Go main module cannot build - missing C libraries: milvus_core, milvus-storage, rocksdb, rdkafka (pkg-config not found)`
- 1 min: `System packages uuid-dev, libaio-dev missing - cannot install without root`
- 2 min: `Default localStorage.path /var/lib/milvus/data requires root - 1 paramtable test fails`
- 1 min: `3 config package tests fail - need etcd server at localhost:2379`
- 1 min: `Python 3.12 vs required <=3.11 - imp module removed, may affect some scripts`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
