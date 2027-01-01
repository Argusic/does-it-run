# magnetissimo

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sergiotapia/magnetissimo, licensed NOASSERTION, written in Elixir.

Evidence and recordings: https://argusic.com/subject/magnetissimo

## Pinned environment

- Project commit: `efab72af245c0fd75f6bfab5bdec390e08412b4c`
- Test commit: `efab72af245c0fd75f6bfab5bdec390e08412b4c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4.7 to 16.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.5 | 4.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/25ac8f0c-87db-40c8-bf6b-08eda9d50955) |
| 2 | pass | 100 | 12 | 8.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7a1ef030-10e8-4793-9ecd-a06cfe5e5b1b) |
| 3 | pass | 100 | 16 | 16.7 | 3 | 3 | standard | reviewed on 2026-12-30 | [run](https://argusic.com/run/15667f19-ed73-43fc-85b0-6021dd148027) |

## What was observed on a clean machine

Attempt 3:

- 8 min: `Erlang OTP 29.1.1 failed to build from source due to missing ncurses dev headers (libncurses-dev not installed, no root).`
- 2 min: `TLS certificate verification failed (max_path_length_reached) when Erlang's :ssl tried to download tailwindcss and esbuild binaries from GitHub and npm.`
- `inotify-tools not installed, preventing filesystem watcher (file_system) from starting.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
