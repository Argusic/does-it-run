# tableau

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/elixir-tools/tableau, licensed MIT, written in Elixir.

Evidence and recordings: https://argusic.com/subject/tableau

## Pinned environment

- Project commit: `6a6c89430113eee6b5fc5aa3140b7c9d034661d7`
- Test commit: `6a6c89430113eee6b5fc5aa3140b7c9d034661d7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.9 to 9.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.2 | 7.9 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/98c8a8ba-949a-463e-81c7-d294c3044bf1) |
| 2 | pass | 100 | 4.5 | 9.1 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/213aa216-f6b4-4bcd-8b77-9fd76eea176f) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `No Elixir/Erlang runtime in container`
- 0.3 min: `ncurses-dev headers/libs missing from system`
- 0.2 min: `Erlang configure: CFLAGS missing -O flag after adding include path`
- 0.1 min: `libtinfo.so symlink broken in extracted .deb`

Attempt 2:

- 3 min: `Erlang configure failed: No curses library functions found`
- `Erlang configure: CFLAGS must contain a -O flag`
- `Erlang crypto configure: Invalid path to option --with-ssl=PATH`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
