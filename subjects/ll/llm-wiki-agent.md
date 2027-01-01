# llm-wiki-agent

**Verdict: runs.** Argusic Score 64 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/SamurAIGPT/llm-wiki-agent, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/llm-wiki-agent

## Pinned environment

- Project commit: `861c6ecb0a754841da6df635e9ae32d8474275e5`
- Test commit: `861c6ecb0a754841da6df635e9ae32d8474275e5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run, run with mocked services
- Valid runs: 3; wall time 4.6 to 19.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 9.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e8650276-cd0a-4c44-bc59-bba93e3271d3) |
| 2 | pass | 100 | 3 | 19.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/66d6e5d6-0fa0-4611-8c43-757e4c700306) |
| 3 | pass with mocks | 72 | 2 | 4.6 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2bb15402-495b-46b9-a03b-b3fd291f1e81) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Piped wikilinks [[Target|Text]] not resolved , false broken-link warnings on every ingest that uses display text`
- 3 min: `Entity and concept pages created by ingest not added to wiki/index.md`
- 2 min: `update_index() used str.replace so only first entry per section survived`

Attempt 3:

- `ingest tool never updates index.md for entity/concept pages - pre-existing bug`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
