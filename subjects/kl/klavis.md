# klavis

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Klavis-AI/klavis, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/klavis

## Pinned environment

- Project commit: `45c9f7da83d1cf43f7429b96f9c8e8153542ea1e`
- Test commit: `45c9f7da83d1cf43f7429b96f9c8e8153542ea1e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 5.1 to 18.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 11 | 14.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/6dc26724-c9ac-4987-a299-df0a6d7494a1) |
| 2 | pass | 100 | 1 | 18.1 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/0c646a26-d7ed-4982-9d07-0b07184b5e57) |
| 3 | pass | 100 | 2 | 5.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/733bf622-d523-4986-a332-c575aad61cb9) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `mcp v2.2.0 renamed streamablehttp_client import to streamable_http_client`
- 3 min: `mcp v2.2.0 replaced @server.list_tools()/@server.call_tool() decorators with on_list_tools=/on_call_tool= constructor kwargs`
- 2 min: `SseServerTransport.connect_sse now sends the HTTP response internally via EventSourceResponse; handle_sse returning Response() caused double-response RuntimeError`
- 1 min: `test_sync_with_http_server assertion matched old HTTPTransport(url=...,mode=...,headers=...) signature`

Attempt 2:

- 1 min: `ImportError: cannot import name 'streamablehttp_client' from mcp.client.streamable_http`
- 5 min: `AttributeError: 'Server' object has no attribute 'list_tools' in server.py (mcp v2.3 removed decorator pattern)`
- 0.5 min: `AttributeError: 'Tool' object has no attribute 'inputSchema' (mcp v2 uses input_schema)`
- 1 min: `AssertionError in test_mcp_client_manager_sync.py::test_sync_with_http_server`
- 2 min: `test_server_integration.py hung across tests and KeyError not caught`

Attempt 3:

- 2 min: `mcp package 2.x renamed streamablehttp_client to streamable_http_client, breaking imports in open-strata/src/strata/mcp_proxy/transport/http.py`
- 1 min: `Test in test_mcp_client_manager_sync.py expected HTTPTransport() call without server_name/auth params`
- 1 min: `mcp 1.11.0 incompatible with pydantic >=2.10 (eval_type_backport missing)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
