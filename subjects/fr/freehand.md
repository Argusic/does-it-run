# FreeHand

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/microsoft/FreeHand, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/freehand

## Pinned environment

- Project commit: `cf09267cec5417682a01cd0c89813f894f5405f6`
- Test commit: `cf09267cec5417682a01cd0c89813f894f5405f6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible, real run
- Valid runs: 3; wall time 25.9 to 46.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 46.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/aa6df716-3b0f-4c2b-861e-8454b38116fd) |
| 2 | fail | 20 | n/a | 31.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/241d9130-16cf-412a-bafe-b3311705e020) |
| 3 | pass | 100 | 0.5 | 25.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/9d938e51-d082-464f-acff-91ebad3834e4) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Environment variable OPENROUTER_API_KEY caused test_the_only_credential_decides_the_provider_of_new_sessions to fail because the test expected no other credentials to exist`
- 5 min: `test_repainting_history_preserves_scroll_selection_search_and_partial_stream failed because NO_COLOR=1 env var caused Rich 15 to strip all ANSI color codes, making theme-switching repaint appear identical`
- 8 min: `test_mcp_lists_the_servers_and_the_tools_of_the_one_picked failed because '· 2 tools' wrapped across lines in the rendered output`

Attempt 3:

- 0.5 min: `OPENROUTER_API_KEY env var was set in the container, making tests fail because login-key logic treated it as another service having credentials`
- 30 min: `MCP tool listing header included the full command path via mcp.describe(), which at ~103+ chars plus prefix exceeded the 118-cell body width in gutter(), causing Rich 15 to wrap 'tools' to the next line`
- 2 min: `NO_COLOR=1 env var was set in the container, which Rich 15 respects and strips all ANSI color codes, so theme-switching tests fail because dark and light themes produce identical output`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
