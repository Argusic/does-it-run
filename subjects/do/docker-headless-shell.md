# docker-headless-shell

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/chromedp/docker-headless-shell, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/docker-headless-shell

## Pinned environment

- Project commit: `4132c9245bb5d9a1eff62d31af80a92039dc3fd4`
- Test commit: `4132c9245bb5d9a1eff62d31af80a92039dc3fd4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 1.9 to 9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 8 | 9 | 3 | 3 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/c8ee9f06-7b8e-4a32-9f4a-e1120e188d8d) |
| 2 | fail | 20 | 15 | 1.9 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/93929a75-b086-4309-b5bd-a20043a61549) |

## What was observed on a clean machine

Attempt 1:

- `systemctl daemon-reload --user fails in container: "Failed to connect to bus: No medium found"`
- 5 min: `Missing required tools: podman, buildah, go, git-lfs, socat`
- 2 min: `build-headless-shell.sh attempts git clone of depot_tools and fetch of chromium source tree (~30GB+), which would take hours/days. Script also has an edge case where LAST variable (line 53) can contain unexpected content if out/last is malf`

Attempt 2:

- 5 min: `podman is not installed (required by test.sh, build.sh, build-image.sh, cleanup.sh)`
- 3 min: `buildah is not installed (required by build-image.sh)`
- 2 min: `go is not installed (required to install verhist tool used by build scripts)`
- 2 min: `git-lfs is not installed (required by Chromium's third_party/litert)`
- 1 min: `systemctl --user fails: Failed to connect to bus: No medium found (install.sh requires systemd)`
- 1 min: `No prebuilt headless-shell archives in out/ directory (test.sh requires one)`
- 1 min: `Disk space insufficient for Chromium build (40G available, ~100G+ required)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
