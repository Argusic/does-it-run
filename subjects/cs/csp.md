# csp

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Point72/csp, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/csp

## Pinned environment

- Project commit: `4247a8b581d5052e13eb97022d94aaaebe44b872`
- Test commit: `4247a8b581d5052e13eb97022d94aaaebe44b872`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 37.9 to 39.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 93.33 | 2.5 | 37.9 | 6 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/29db2a1b-d40d-45f5-bae9-929d251a418f) |
| 2 | pass | 100 | 14 | 39.7 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/63d2e0c0-4758-4a20-8370-6120be18e1e8) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Source build failed: missing python3-dev headers (Development.Embed component not found)`
- `Source build failed: vcpkg dependency tree incomplete - arrow, parquet, thrift, librdkafka, gtest not fully installed`
- `test_examples.py collection error: examples directory not bundled in PyPI wheel`
- 1 min: `test_websocket.py collection error: missing python-rapidjson`
- 1 min: `test_db.py failures: missing tzdata package`
- 1 min: `test_dateframe::test_perspective failure: missing anywidget`

Attempt 2:

- 1 min: `vcpkg submodule had wrong SHA; needed initialization at commit 9c5c2a0ab75aff5bcd08142525f6ff7f6f7ddeee`
- 2 min: `zip/unzip not installed (no root), needed by vcpkg bootstrap`
- 5 min: `thrift build failed due to missing flex (system package, no root)`
- 3 min: `CMake could not find Python development headers (libpython3.12-dev not installed)`
- 1 min: `Missing platform-specific pyconfig.h (x86_64-linux-gnu/python3.12/pyconfig.h)`
- 1 min: `cspbaselibimpl unconditionally linked against csp_arrow_adapter even when adapter disabled`
- 1 min: `Out of memory (OOM) during parallel C++ compilation, compiler killed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
