# molotov

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tarekziade/molotov, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/molotov

## Pinned environment

- Project commit: `487aa219fdfefe0ea7c4d5e3461921fb673d91c5`
- Test commit: `487aa219fdfefe0ea7c4d5e3461921fb673d91c5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.7 to 27.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 5.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/2fb0fa6b-ee3a-49ff-9680-3e0205493e63) |
| 2 | pass | 100 | 1 | 27.4 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/b42824fb-eae3-4394-8ed9-4ff8ce988450) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `lsof not available in container - conftest.py used subprocess to call lsof for FD leak detection`
- 5 min: `aiohttp 3.14 requires 'stream_writer' kwarg for ClientResponse.__init__ - _respkw() in support.py missing it`
- 3 min: `aiohttp 3.14 changes body payload handling - _body2str in listeners.py failed with TypeError on BytesPayload after import mock`
- `test_console.py test_multiprocess and test_simple_usage fail due to event-loop pollution between tests (already conditionally skipped on CI via GITHUB_ACTIONS env var)`

Attempt 2:

- 2 min: `lsof not installed; conftest.py get_opened_fds() failed with FileNotFoundError on every test collection`
- 3 min: `aiohttp 3.14 ClientResponse.__init__ requires stream_writer kwarg`
- 3 min: `aiohttp 3.14 body setter wraps bytes in BytesPayload; _body2str fails to decode`
- 2 min: `Console test regex expected <style fg=gray> tags only in TerminalController mode`
- 2 min: `Console multiprocess test asserts stdout== but SimpleController dumps PID-prefixed content`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
