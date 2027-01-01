# gentle-shell-gpui

**Verdict: runs.** Argusic Score 92.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Gentleman-Programming/gentle-shell-gpui, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/gentle-shell-gpui

## Pinned environment

- Project commit: `996a602276ff0d942aed5b9aee1f2535d0bce597`
- Test commit: `996a602276ff0d942aed5b9aee1f2535d0bce597`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 29.1 to 79.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 93.33 | 80 | 79.9 | 6 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/930c7463-efcf-4d3d-857d-1534bedbe86e) |
| 2 | pass with mocks | 92 | 25 | 29.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/cae61acf-fdb6-4461-a729-683eaea59955) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Rust compiler not found in container`
- 15 min: `Missing system -dev packages (glib, xkbcommon, wayland, vulkan, gtk3, webkit2gtk, gstreamer, etc.)`
- 3 min: `Broken .so symlinks in sysroot pointing to missing runtime .so.0 files`
- 2 min: `Missing runtime shared libraries (libxslt, libmanette, libenchant, libhyphen, libsecret) for test execution`
- `pi-rpc: remote::tests::one_address_cannot_hold_every_authentication_slot fails with 'Cannot assign requested address (os error 99)'`
- `gentle-shell-server: host::tests::ownership_covers_notify_writer_after_shutdown fails intermittently in parallel runs (passes individually)`

Attempt 2:

- `Missing Linux system development libraries (glib, gobject, gtk, webkit2gtk, gstreamer, etc.) - the gentle-shell-gpui GUI binary cannot build without them`
- 5 min: `IPv6 is unavailable in the container - test 'one_address_cannot_hold_every_authentication_slot' in pi-rpc failed when binding to ::1`
- `Flaky test 'ownership_covers_notify_writer_after_shutdown' in gentle-shell-server - deliberately panics on first attempt (tests controlled panic scenarios), passes on internal retry`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
