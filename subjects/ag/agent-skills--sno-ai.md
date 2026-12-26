# agent-skills

**Verdict: runs with mocks.** Argusic Score 52 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sno-ai/agent-skills, licensed Apache-2.0, written in Shell.

Evidence and recordings: https://argusic.com/run/7e68e710-595f-4cf2-95e2-89d2ee0331ab

## Pinned environment

- Project commit: `2ee67117431a51259c7844e96764a69a6b48acd5`
- Test commit: `2ee67117431a51259c7844e96764a69a6b48acd5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 13.9 to 17.9 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 13.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7e68e710-595f-4cf2-95e2-89d2ee0331ab) |
| 2 | pass with mocks | 84 | 82 | 17.9 | 5 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/16c8bced-2edb-4e27-9dea-085b2d3a46f6) |

## What was observed on a clean machine

Attempt 2:

- 5 min: `medic selftest failed: tmux binary not found in container; test tried to symlink from empty command -v result`
- 12 min: `catch-report selftest failed: sqlite3 CLI not installed; test uses it for OpenCode SQLite database queries`
- 3 min: `sno-cli selftest requires real sno binary on PATH or SNO_BIN env var; validates SKILL.md command references against sno --help output`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
