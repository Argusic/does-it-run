# ddgs

**Verdict: runs.** Argusic Score 81.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/deedy5/ddgs, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/ddgs

## Pinned environment

- Project commit: `70a5635510fb8d5b15d5ba6ceced6a67e212149b`
- Test commit: `70a5635510fb8d5b15d5ba6ceced6a67e212149b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.4 to 12.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 1 | 12.2 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a029bc02-8162-4ad8-832e-0b39e9e6d191) |
| 2 | pass | 80 | 0.3 | 5.4 | 2 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f453f9cf-5144-4b2a-a5cf-6b8b6b280a65) |
| 3 | pass | 85 | 1 | 9.8 | 4 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/de13bd3c-4f3e-4a2a-8556-f8c9669e60df) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `test_videos_search, test_videos_command, test_books_search, test_books_command fail , DuckDuckGo videos API and Anna's Archive return HTTP 403 from this container's IP`

Attempt 2:

- 2 min: `videos search (duckduckgo) returns no results - YouTube/DuckDuckGo video API likely blocked in this container network`
- 1 min: `books search (annasarchive) returns no results - Anna's Archive likely blocked in this container network`

Attempt 3:

- 5 min: `test_books_search: Anna's Archive (annas-archive.gd/gl/pk) returns 404 - site shut down Dec 16, 2026`
- 10 min: `test_videos_search: DuckDuckGo v.js endpoint returns 403 or no results with provided VQD token`
- 3 min: `test_images_search: intermittent TimeoutException connecting to duckduckgo.com (network/rate-limit)`
- 1 min: `mypy: 34 errors in api_server/cli from optional deps (fastapi, uvicorn, mcp) not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
