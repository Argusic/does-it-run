# webframe

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tractordev/webframe, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/webframe

## Pinned environment

- Project commit: `25c24cb61aadbce8f23cf46e6dd09abaad4d2143`
- Test commit: `25c24cb61aadbce8f23cf46e6dd09abaad4d2143`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.7 to 19 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 20 | 19 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/f4af2226-a9fe-4607-b1ff-6417910e896f) |
| 2 | pass | 100 | 13 | 13.7 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/18814c26-34a2-40d5-b6ab-bfa9e380dab6) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go not installed in container`
- 4 min: `WebKitGTK 6.0 shared libraries not found on system`
- 5 min: `WebKitGTK 6.0 requires bubblewrap sandbox which fails (no user namespaces)`
- 5 min: `4.1 subprocess binaries not found at hardcoded /usr/lib path`
- 2 min: `Missing dbus-launch, xdg-dbus-proxy, bubblewrap`

Attempt 2:

- 2 min: `Go not found in container`
- 4 min: `WebKitGTK shared library not installed`
- 3 min: `WebKit spawns helper processes at hardcoded /usr/lib path (unwritable)`
- 1 min: `No D-Bus session bus available`
- 2 min: `TLS support not available (https://example.com failed)`
- 1 min: `libproxy and gnome-proxy GIO modules crashed on missing deps`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
