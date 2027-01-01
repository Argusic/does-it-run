# lollms_hub

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ParisNeo/lollms_hub, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/lollms-hub

## Pinned environment

- Project commit: `eb5a10676d7d0536b37d07220c9bf590fb2f74c9`
- Test commit: `eb5a10676d7d0536b37d07220c9bf590fb2f74c9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 12.9 to 40.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 12 | 40.5 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/9c25091d-e893-4935-9a63-30b79b969da1) |
| 2 | pass | 100 | 13 | 12.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f85b1b82-7474-4a7a-875a-0fb6ab7662c1) |

## What was observed on a clean machine

Attempt 1:

- 6 min: `run.sh hub installer froze waiting on TTY input (read blocks) and ./run.sh exited 126 because it lacked +x; it also tries sudo apt for missing cairo dev headers`
- 3 min: `Mock Ollama backend was unreachable from the hub because the hub bound its outbound connection to the Docker gateway 127.0.0.11 while my first mock listened only on 127.0.0.1`
- 5 min: `A DB-full API key owned by non-admin user 2 defaulted to NoneType user during streaming, crashing the proxy task; gunicorn default (non-setsid) invocations also kept dying ~40s after start in this container`
- 4 min: `Streaming returned only '{}' until the mock was upgraded to HTTP/1.1 chunked transfer; httpx then delivered chunks and the hub streamed them`
- 1 min: `The repo ships only dummy tests (tests/test_dummy.py: 3 assertions) and no test_api/test_core directories despite DEVELOPMENT.md describing them`

Attempt 2:

- 2 min: `safe_store library v3.9.1 uses Tuple type annotation in store.py without importing it, causing NameError`
- 5 min: `App defaults to sentense_transformer vectorizer which triggers auto-install of torch + sentence-transformers (heavy) at startup`
- 1 min: `migrations.py dict literal used 'null' instead of Python None for a None default value`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
