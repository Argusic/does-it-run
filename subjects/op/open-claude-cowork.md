# open-claude-cowork

**Verdict: runs with mocks.** Argusic Score 68 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/composio-community/open-claude-cowork, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/open-claude-cowork

## Pinned environment

- Project commit: `52335ef50fd033cb5ce87068be0b5b546fa5b73d`
- Test commit: `52335ef50fd033cb5ce87068be0b5b546fa5b73d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 4 to 10.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3 | 10.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/7879a769-f97b-421c-b15e-f22b84413133) |
| 2 | fail | 20 | n/a | 4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b2fd1f48-56a7-4b84-b10c-69b6a681061f) |
| 3 | pass with mocks | 92 | 8 | 7.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/e713850b-dbe6-4129-b43a-b5c9c5c6bed0) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Composio SDK throws fatal error when COMPOSIO_API_KEY is unset - crashes server startup`
- 2 min: `Opencode binary not found (spawn opencode ENOENT) - optional provider cannot initialize`
- 1 min: `Electron SUID sandbox helper not configured in container; dbus not available`

Attempt 3:

- 3 min: `@composio/core (v0.5.1) failed to initialize with real API keys - returns 401 Invalid API key format; module uses globalThis.crypto.randomUUID which requires a valid Composio session`
- 2 min: `@opencode-ai/sdk createOpencode spawns 'opencode serve' binary which is not installed (ENOENT)`
- 1 min: `Electron requires --no-sandbox flag in this container environment (SUID sandbox misconfiguration)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
