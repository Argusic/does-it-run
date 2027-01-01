# wreq-js

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sqdshguy/wreq-js, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/wreq-js

## Pinned environment

- Project commit: `3e5c4d4bde7a9ec4280a458fb9577d425095df10`
- Test commit: `3e5c4d4bde7a9ec4280a458fb9577d425095df10`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 5.3 to 28.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 27 | 28.2 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/80fbe0de-4e60-447f-bef8-075e6ab75e1f) |
| 2 | pass | 100 | 4 | 5.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/3d2ae3a1-03da-4af6-9966-88166ab5dac8) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18 system-installed, need >=20`
- 1 min: `No Rust toolchain`
- 15 min: `Rust build from source fails , btls-sys crate needs libclang for bindgen, and system has no libclang-dev. Downloaded libclang deb but still missing clang resource files for stddef.h`
- 2 min: `Prebuilt binary missing setCookies (plural) , the Rust source exports fn set_cookies but the published binding predates that addition`
- 2 min: `wreq Rust HTTP library drops non-UTF8 header byte sequences , test expects raw latin1 Location header bytes`
- 2 min: `5 session tests requiring native setCookies (sameSite validation, batch error rollback, expired cookie filtering) cannot run with JS polyfill`

Attempt 2:

- 1 min: `System Node.js v18.19.1 is too old (package requires >=20)`
- 1 min: `No Rust toolchain available, native addon cannot be built from source`
- 0.5 min: `Root optionalDependencies was null, prebuilt binding didn't auto-install`
- 0.5 min: `TypeScript build output missing, type conformance tests fail without dist/`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
