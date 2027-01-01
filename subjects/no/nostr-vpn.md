# nostr-vpn

**Verdict: runs.** Argusic Score 94 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mmalmi/nostr-vpn, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/nostr-vpn

## Pinned environment

- Project commit: `2f8ab6a35eee75fffb7d2bdd9b0c419ef9dc6883`
- Test commit: `2f8ab6a35eee75fffb7d2bdd9b0c419ef9dc6883`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 22.4 to 32.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.25 | 32.3 | 1 | 1 | standard | reviewed on 2026-12-28 | [run](https://argusic.com/run/079ffbeb-cddf-4e43-930f-9a25b9fc93ca) |
| 2 | pass with mocks | 88 | 18 | 22.4 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/aa210176-a8de-4e04-aa65-ffff77b900cd) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Missing system package libdbus-1-dev required by bluer->dbus->libdbus-sys build dependency (no root to apt install)`

Attempt 2:

- 2 min: `No Rust toolchain installed in container`
- 2 min: `Missing dbus-1.pc needed by libdbus-sys build for pkg-config`
- 1 min: `Missing libdbus-1.so linker symlink (only .so.3 present)`
- 3 min: `Test corrupt_network_cleanup_ownership_remains_fail_closed failed , cleanup directory created with default 0o755 permissions failed daemon ownership check`
- `Two paid_exit_probe tests fail with AddrNotAvailable binding to test IPs (environment-specific in this container)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
