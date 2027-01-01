# UniVA

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/UniVA-Verse/UniVA, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/univa

## Pinned environment

- Project commit: `56b15e9d0d2eac7ca1c439c9fff8277f27ee990e`
- Test commit: `56b15e9d0d2eac7ca1c439c9fff8277f27ee990e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 4.7 to 8.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5 | 8.7 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/9a8c18e4-9757-4d7b-8498-cb5ad7dd3f29) |
| 2 | pass with mocks | 92 | 3 | 4.7 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bfe6970a-28b5-445d-b0b7-3b65b2ff262b) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Hardcoded absolute paths in univa/config/mcp_configs.json pointed to original author's machine (/home/zhengyangliang/UniVideo)`
- `Dependency version conflicts: mcp-types expects pydantic>=2.12 (installed 2.11.7), httpx2 expects idna>=3.18 (installed 3.10), cryptography expects cffi>=2.0 (installed 1.17.1)`

Attempt 2:

- 0.5 min: `Externally managed Python environment (PEP 668)`
- 0.2 min: `univa_server.py required .env to exist at the project root`
- 0.3 min: `config.py had broken import: from auth.auth_service import AuthService`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
