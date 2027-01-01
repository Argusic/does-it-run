# jazz

**Verdict: runs.** Argusic Score 96.9 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/garden-co/jazz, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/jazz

## Pinned environment

- Project commit: `2a14de32bc7a91e7747a5049adbb84d2d40278ac`
- Test commit: `2a14de32bc7a91e7747a5049adbb84d2d40278ac`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 82.3 to 83.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 96.67 | 82 | 82.3 | 6 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/7927ad8e-15f0-49e7-9eed-0dd81bc17d1b) |
| 2 | pass | 97.14 | 83 | 83.8 | 7 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/9aba5938-9916-4ac6-aadc-b2f0561a5626) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Container had Node 18 (repo needs >=22) and no pnpm/corepack; pnpm install could not run`
- 8 min: `No Rust toolchain (rustc/cargo missing)`
- 18 min: `RocksDB bindgen failed: Unable to find libclang (no libclang-dev, no root to install it)`
- 10 min: `cargo test aborted with 'thread has overflowed its stack' on default 2MB test threads`
- 3 min: `Browser (vitest playwright) tests failed: chromium_headless_shell-1208 executable missing`
- 6 min: `auth-simple-chat browser test 2/3 fail: AccountAuthError invalid_identity_token because test JWTs lack an iss claim required by identityFromToken`

Attempt 2:

- 2 min: `Node.js v18 is too old (requires >=22.12)`
- 10 min: `libclang not found for bindgen`
- 2 min: `libLLVM.so.18.1 not found for libclang`
- 2 min: `stddef.h not found by clang bindgen`
- 1 min: `pnpm install had EACCES for global install`
- 1 min: `pnpm install failed on postinstall (react-native-builder-bob with Node 18)`
- `pnpm build failed on jazz-tools TypeScript compilation: Cannot find module 'jazz-rn/relay'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
