# Codync

**Verdict: runs.** Argusic Score 95 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/leepokai/Codync, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/codync

## Pinned environment

- Project commit: `013ec4c4023f58c8061293f09bb9922cbe57725c`
- Test commit: `013ec4c4023f58c8061293f09bb9922cbe57725c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 9.3 to 22.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 95 | 22 | 22.2 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/b6ba3f83-2eee-4c68-87c3-a9843247ee73) |
| 2 | pass | 95 | 12 | 9.3 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/daabb522-2230-4281-9a38-e70e26f2bb03) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js 18 lacks --experimental-strip-types and registerHooks needed by desktop & cloud tests`
- `7 desktop tests (ssh-command.test.ts) fail: /usr/bin/ssh not installed and openssh-client cannot be installed without root`
- 2 min: `Cloud tests failed with rolldown WASM binding from stale Node 18 node_modules`
- `E2E tests failed with host didn't start due to port contention in parallel test runner`

Attempt 2:

- 8 min: `Desktop 7/131 tests failed in ssh-command.test.ts: /usr/bin/ssh not found in container (no root for openssh-client install)`
- 4 min: `Cloud npm test needed Node 22+ (was 18); vitest/rolldown native bindings failed with Node 18 install`
- 3 min: `Rust toolchain was absent; rustup installed 1.99.0 matching rust-toolchain.toml`
- 3 min: `Desktop npm ci needed Node 24+ for registerHooks in node:module (was 18)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
