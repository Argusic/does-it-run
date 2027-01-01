# shopkeeper-agent

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/didilili/shopkeeper-agent, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/shopkeeper-agent

## Pinned environment

- Project commit: `8045fa4d61608f58df551fda6cd1a70529bb5b67`
- Test commit: `8045fa4d61608f58df551fda6cd1a70529bb5b67`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 7.4 to 30.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 28 | 30.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/a5533f57-0a77-43d5-ae9e-16b1608f73c6) |
| 2 | fail | 20 | n/a | 7.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9f5f1360-f69c-446b-a04c-1e40dcf78182) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Config requires LLM_API_KEY; omegaconf.InterpolationResolutionError without it`
- 3 min: `pip install -e . fails: setuptools flat-layout (app, conf, docker, prompts, frontend)`
- 20 min: `App lifespan requires external MySQL/Qdrant/ES/TEI/LLM not present in container`
- 3 min: `Manual pip venv (langchain-huggingface 1.2.3) rejects embedding model=URL; uv pin 1.2.1 accepts it`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
