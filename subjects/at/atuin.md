# atuin

**Verdict: runs.** Argusic Score 66.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/atuinsh/atuin, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/atuin

## Pinned environment

- Project commit: `1b812b3fcf84a381e3f82935cdc5ac924b7fb697`
- Test commit: `1b812b3fcf84a381e3f82935cdc5ac924b7fb697`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 45.9 to 79.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 7.5 | 70.2 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/90ea8537-28f3-4340-a094-39eac299f7ff) |
| 2 | fail | 20 | n/a | 79.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b6f6592e-2623-4038-b1d7-ada590cd56d9) |
| 3 | pass | 100 | 12.3 | 45.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/5e592c3c-c202-4a58-9880-c589bb725cf9) |

## What was observed on a clean machine

Attempt 1:

- `atuin-daemon e2e test 'saboteur' fails to link: linker gets SIGBUS (out of memory) with 7+ rustc processes. The daemon library itself compiles fine, only the e2e test binary exceeds available memory during ld.`

Attempt 3:

- 0.3 min: `rustc and cargo were not installed; rustc --version returned 'rustc: not found'.`
- 3 min: `cargo test --locked failed in atuin-server test db_password_file because no Postgres was listening on localhost:5432 (Cannot assign requested address, os error 99).`
- 0.5 min: `initdb from the extracted package failed with 'libpq.so.5: cannot open shared object file'.`
- 0.5 min: `Postgres failed to start because /var/run/postgresql was absent and it could not create its lock file there.`
- 1 min: `atuin search and atuin stats failed with 'Failed to find $ATUIN_SESSION in the environment' when run outside shell init.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
