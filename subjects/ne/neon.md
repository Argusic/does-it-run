# neon

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/neondatabase/neon, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/neon

## Pinned environment

- Project commit: `fa504217c61bbcaf5c512d75830564541f917f8f`
- Test commit: `fa504217c61bbcaf5c512d75830564541f917f8f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible, real run
- Valid runs: 3; wall time 40.6 to 92.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | 91 | 92.6 | 15 | 15 | standard | not yet reviewed | [run](https://argusic.com/run/59b24a30-586e-4cbe-a843-cfe27b3d3500) |
| 2 | fail | 20 | n/a | 64.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3873d80d-cb70-42fe-90b3-1295bd8a80a0) |
| 3 | pass | 100 | 30 | 40.6 | 9 | 9 | standard | not yet reviewed | [run](https://argusic.com/run/4396dcea-ee57-468c-bab6-caf4b7f38d5f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `protoc not found - required for protobuf compilation`
- 1 min: `protoc include files missing (google/protobuf/*.proto)`
- 10 min: `libclang not found - required by bindgen for postgres_ffi`
- 8 min: `clang builtin headers (stddef.h etc) missing - bindgen could not find them`
- 5 min: `neon-pg-ext build failed: libcurl headers and library missing`
- 1 min: `neon-pg-ext build failed: libpq-events.h not found (wrong include path)`
- 2 min: `Linker OOM on storage_scrubber binary`
- 1 min: `endpoint_storage binary not built initially`
- 1 min: `PostgreSQL v17 submodule not initialized`
- 3 min: `PostgreSQL configure failed: bison, flex, m4 not found`
- 4 min: `PostgreSQL configure failed: ICU library not found (missing .pc files and headers)`
- 1 min: `PostgreSQL configure failed: readline library not found`
- 1 min: `PostgreSQL configure failed: zlib not found and libseccomp not found`
- 3 min: `PostgreSQL link failed: static ICU libs need C++ link flags`
- 1 min: `neon_local start failed initially because endpoint_storage binary missing`

Attempt 3:

- 1 min: `rustc and cargo were not installed; rustc: not found`
- 1 min: `vendor/postgres-v14 through v17 submodules were empty, so Postgres configure could not run`
- 3 min: `Postgres configure failed with configure: error: flex not found; flex also needed m4, which was absent`
- 3 min: `postgres_ffi build failed: Unable to find libclang`
- 2 min: `postgres_ffi build failed: /usr/include/stdio.h: stddef.h file not found`
- 5 min: `make -j4 cargo build was SIGKILLed by the 8 GB cgroup memory limit`
- 5 min: `Compute startup failed: neon.so had undefined symbol GSS_C_NT_HOSTBASED_SERVICE because a dangling libcurl.so caused static curl linking`
- 6 min: `Branch endpoint received pg_port 55434, colliding with main endpoint internal HTTP port 55434; psql reported invalid response to SSL negotiation: H`
- 1 min: `Cluster services exited when the launching shell session closed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
