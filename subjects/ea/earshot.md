# earshot

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Leonxlnx/earshot, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/earshot

## Pinned environment

- Project commit: `591fa3e028032e6dce56620a20e932e35667e8d8`
- Test commit: `591fa3e028032e6dce56620a20e932e35667e8d8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 12.2 to 32 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1 | 32 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/9146a1e0-e3f0-495f-9ac2-99f6b9861d09) |
| 2 | pass | 100 | 1 | 18.2 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c4554c46-84a1-4ebd-a778-ae4717728136) |
| 3 | pass | 100 | 1.2 | 12.2 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bfa46048-e594-4188-acf4-06dabd99e2a0) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `12 test_interfaces.py tests failed: FakeRequests SLEEP pollution from subprocess via global time.sleep monkeypatch (8 LLM tests) + missing 'mcp' module (4 MCP tests)`

Attempt 3:

- 8 min: `tests/test_interfaces.py: 6 tests failed because f.calls[0] assumed the first FakeRequests call was a POST, but cache-write retries (os.replace OSError) in audio.py and clap.py produced SLEEP entries first in this container`
- 4 min: `test_llm_network_failures_are_readable expected len(f.calls) == 1 for a Timeout, but the POST call is now recorded before the exception is raised`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
