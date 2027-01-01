# RuView

**Verdict: runs.** Argusic Score 96.2 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ruvnet/RuView, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/ruview

## Pinned environment

- Project commit: `dd02efe2fe129ae8068e9b805ea35aaa660e47dd`
- Test commit: `dd02efe2fe129ae8068e9b805ea35aaa660e47dd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.2 to 35.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 94.29 | 32 | 35.8 | 7 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/722c21f2-8b8c-48c3-bb88-09b6f0784aae) |
| 2 | pass | 100 | 10 | 6.2 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/28ece27f-3e56-4048-97fb-d797a730c381) |
| 3 | pass | 94.29 | 11 | 12.6 | 7 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/41d16b7e-0539-4f6c-9375-0be25069eaf9) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No rustc/cargo installed on system`
- 2 min: `Git submodules not initialized (vendor/rufield etc missing)`
- 5 min: `Python modules numpy/scipy/pydantic missing`
- 1 min: `pytest args --cov from pyproject.toml cause unrecognized argument error`
- 1 min: `pytest-asyncio missing: async tests fail`
- `Rust workspace build fails on glib-sys system library dependency (sensing-server crate chain)`
- `wifi-densepose-signal and dependent crates hang during compilation (heavy nalgebra/simba dep)`

Attempt 2:

- `bcrypt 5.x incompatible with passlib , UserManager.hash_password/verify_password fail with ValueError`
- `test_metrics.py TestMetricsService.test_init fails , missing prometheus_client`

Attempt 3:

- 1 min: `System Python rejected pip install with 'externally-managed-environment' (PEP 668).`
- 4 min: `verify Phase 6 reported all 12 crates missing because crates.io returns HTTP 403 to curl's default User-Agent.`
- 3 min: `install.sh looked for v1/requirements-lock.txt, which does not exist, and silently fell back to unpinned numpy/scipy.`
- 5 min: `cargo build failed because workspace member v2/crates/ruview-swarm/Cargo.toml was absent; git submodules were uninitialized.`
- `sensing-server --version exited 2 with 'unexpected argument' because the clap command has no version attribute.`
- 3 min: `Homecore strict doctor exited 1 on Node 18.19.1 because the package requires Node >=20.`
- `GTK/WebKit development libraries (gtk+-3.0, webkit2gtk-4.1, glib-2.0) are missing, so the desktop/full-workspace gate could not be built without root.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
