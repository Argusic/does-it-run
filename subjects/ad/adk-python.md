# adk-python

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/google/adk-python, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/adk-python

## Pinned environment

- Project commit: `9625b06c9a1be6b9ecd85225657690ae5c0e9d3e`
- Test commit: `9625b06c9a1be6b9ecd85225657690ae5c0e9d3e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run, run with mocked services
- Valid runs: 3; wall time 13.6 to 58.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 58.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0849274b-6637-494a-845e-4257cf5d9f8d) |
| 2 | pass | 100 | 0.5 | 13.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a33ce9d1-4407-4d89-a357-1749004308af) |
| 3 | pass with mocks | 92 | 12 | 26.4 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/a4639397-bc31-47e7-be19-b42b9ad7ac47) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `test_entry_point_loads_only_allowlisted_packages failed: sitecustomize (system apport hook) loaded at interpreter startup not in allowlist`

Attempt 3:

- 2 min: `uv was not installed and no uv.lock exists (it is gitignored), so the adk-setup skill's 'uv sync --all-extras' path was unavailable.`
- 3 min: `Installing optional deps without constraints pulled opentelemetry-api 1.46.1, conflicting with google-adk's requirement <=1.42.1.`
- 4 min: `pytest collection produced 152 errors from missing optional test dependencies (a2a, mcp, google.cloud, vertexai, litellm, etc.).`
- 1 min: `Two agent tests failed because VertexAiSearchTool bypass tests required google-cloud-discoveryengine.`
- 5 min: `Two import-loading tests failed because Ubuntu's /usr/lib/python3.12/sitecustomize.py (apport) is imported at startup and counted as an eager third-party package.`
- 4 min: `One full-suite run had test_litellm.py::test_function_declaration_to_tool_param_response_schema_exceeds_max_length_budget fail under xdist.`
- 1 min: `The first adk api_server/adk web start blocked on an interactive telemetry-consent prompt.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
