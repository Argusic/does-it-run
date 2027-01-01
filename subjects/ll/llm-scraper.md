# llm-scraper

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mishushakov/llm-scraper, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/llm-scraper

## Pinned environment

- Project commit: `2b43d999a17eac040f7cc315fc21dd526870564f`
- Test commit: `2b43d999a17eac040f7cc315fc21dd526870564f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 7.1 to 49.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 23.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/9cb495bc-81b4-49a2-b8c1-5d59c6a77d2b) |
| 2 | pass with mocks | 92 | 47.6 | 49.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/692a91e5-7e67-4ff7-b7aa-1e68bc95fb4c) |
| 3 | pass with mocks | 92 | 1 | 7.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/b3d43b8e-0660-4053-98f9-a604d72c4d15) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `vitest 4.x requires Node 20+ (container has Node 18.19.1)`

Attempt 2:

- 8 min: `System Node 18.19.1 lacks node:util.styleText required by vitest 4.1.8 (engines ^20.19.0||>=22.12.0); npm ci succeeded but vitest crashed at startup`
- 5 min: `@rolldown/binding-linux-x64-gnu missing after npm ci (rolldown native binding absent from node_modules, vitest startup failed MODULE_NOT_FOUND)`
- 3 min: `Playwright browsers not installed - chromium.launch threw: Executable does not exist at ~/.cache/ms-playwright/chromium_headless_shell-1208`

Attempt 3:

- 1 min: `vitest 4.x requires Node 20+ but container has Node 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
