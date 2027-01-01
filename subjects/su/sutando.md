# sutando

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sonichi/sutando, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/sutando

## Pinned environment

- Project commit: `90f010e309c156706f2a85b430d88aeb635b809b`
- Test commit: `90f010e309c156706f2a85b430d88aeb635b809b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 16.2 to 31.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 31.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/86c4fa44-c326-4b25-9365-e04ab3fe4043) |
| 2 | pass with mocks | 92 | 3 | 16.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/3a8341e7-1ed0-4e18-880a-3d04e0ce578e) |

## What was observed on a clean machine

Attempt 2:

- `Node.js v18.19.1 instead of required >=22.5.0 , 3 TS test files (conversation-server-fastpath-execfile, conversation-server-no-hallucination, conversation-server-owner-local-date) fail because import.meta.dirname is undefined in Node 18, an`
- 2 min: `tmux not installed , core-input-watch and runtime-health tests would fail`
- 2 min: `lsof not installed , archive-stale-results tests would fail`
- 2 min: `Python packages missing , discord-py, slack-bolt, detect-secrets needed by bridge and redaction tests`
- 2 min: `libtirpc3, libutempter, libevent shared libraries missing , lsof and tmux extracted binaries could not run`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
