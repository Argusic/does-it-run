# DB-GPT

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/eosphoros-ai/DB-GPT, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/db-gpt

## Pinned environment

- Project commit: `ca9f014cb3ead157ca2ee6ce645658f5fb55138c`
- Test commit: `ca9f014cb3ead157ca2ee6ce645658f5fb55138c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 5.1 to 16.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 16.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/a2a123bc-d71b-49ed-bf2f-a66cd4bc76c8) |
| 2 | pass | 100 | 3.4 | 5.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/6ca43f80-eabd-467d-83fe-ada209cd584c) |
| 3 | pass | 100 | 3 | 5.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/113fcf13-de2a-4d37-97d1-ead7a8f14591) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Optional litellm dependency missing for proxy model tests (ModuleNotFoundError)`
- 1 min: `pilot_template directory not accessible from workspace_provisioning module in development mode (6 workspace tests failed)`
- 2 min: `skill_upload endpoint had no path traversal validation (3 tests failed)`
- 3 min: `attachment_react_adapter tests patched agentic_data_api.StreamingResponse but endpoint now uses _AgentStreamingResponse (2 tests failed)`

Attempt 2:

- 0.5 min: `uv sync failed: 'default-groups = ["dev"]' in dbgpt-core/pyproject.toml references a 'dev' dependency group that is not defined in '[dependency-groups]'`
- 2 min: `22 litellm tests fail: litellm 1.72.6 uses 'aiohttp.ConnectionTimeoutError' but aiohttp 3.8.4 (pinned by the project) does not expose that attribute`
- 0.3 min: `provider_test.py error: missing 'provider' fixture , this test expects to be parametrized externally`
- 0.1 min: `Non-fatal: 'libro' binary not found , start libro exception: No such file or directory`

Attempt 3:

- 1 min: `uv 0.13.x requires 'dependency-groups.dev' or 'default-groups = []' but the project uses deprecated 'dev-dependencies'`
- 0.5 min: `packages/dbgpt-core/pyproject.toml had 'default-groups = ["dev"]' which required changing to '[]'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
