# magpie

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/yetone/magpie, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/run/54b0a246-2004-416f-b756-008aae545637

## Pinned environment

- Project commit: `22358d5d6eee8b1126d3c3c0c29506685a0c89ca`
- Test commit: `22358d5d6eee8b1126d3c3c0c29506685a0c89ca`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 5 to 9 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 8.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/54b0a246-2004-416f-b756-008aae545637) |
| 2 | pass | 100 | 18 | 5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e7e58286-c52b-4e01-b570-c1f6c87bd81a) |
| 3 | pass with mocks | 92 | 5 | 9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/4a6504bf-0ff5-4fab-8ea5-36fef43ad93a) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Go compiler (golang) not installed in container`

Attempt 3:

- 1 min: `Go toolchain was not installed ('go: not found').`
- 2 min: `'go vet ./...' and 'make test' failed because pkg-config could not find glib-2.0, gtk4, or webkitgtk-6.0.`
- 1 min: `The prebuilt desktop binary exited 127 on DISPLAY=:99 with 'libwebkit2gtk-4.1.so.0: cannot open shared object file'.`
- 1 min: `A backgrounded 'magpie serve' process was reaped when its launching shell exited.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
