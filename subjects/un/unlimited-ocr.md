# Unlimited-OCR

**Verdict: runs with mocks.** Argusic Score 71 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/baidu/Unlimited-OCR, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/unlimited-ocr

## Pinned environment

- Project commit: `92ad94b53a51950fea0416aced42331dfb4dd59e`
- Test commit: `92ad94b53a51950fea0416aced42331dfb4dd59e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 14.2 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 8 | 14.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/63485185-fc92-40a6-b8e7-70bb866e15bf) |
| 2 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/06303a8c-bf1c-4c32-80fb-0e8e31734b49) |
| 3 | fail | 50 | 8.5 | 14.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5d81d84c-3caa-482b-a674-c4818425dcab) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `no uv on machine`
- 22 min: `SGLang server requires CUDA and none is present`
- 12 min: `infer.py crashed with 'SGLang server exited early' even though a healthy server was already up`
- 35 min: `remote-code mock model failed with DynamicCache error, tuple output, missing ModelOutput import, and malformed tokenizer.json`

Attempt 3:

- `No CUDA GPU available - model inference requires GPU. SGLang wheel requires torch==2.9.1 and CUDA. transformers-based inference requires .cuda() call which fails on CPU-only system.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
