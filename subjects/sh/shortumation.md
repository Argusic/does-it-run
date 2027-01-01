# Shortumation

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/asosnovsky/Shortumation, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/shortumation

## Pinned environment

- Project commit: `f0618944300df6e452fbc179d6c622198f016870`
- Test commit: `f0618944300df6e452fbc179d6c622198f016870`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.8 to 8.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 7.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/673aa103-c576-48b0-bfe5-04501c2a1990) |
| 2 | pass | 100 | 68 | 8.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/45152975-d5d9-46e2-be50-2e90fdcfc6e8) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Missing httpx for Starlette TestClient`
- 1 min: `httpx 0.29 dropped json param from delete()`
- 1 min: `to_json() included null fields mismatching API response`

Attempt 2:

- 5 min: `PyYAML==6.0 specifier is yanked from PyPI`
- 1 min: `httpx not included in setup.py dependencies but required by starlette TestClient`
- 8 min: `starlette 0.35.1 TestClient incompatible with httpx >=0.28 (passed app kwarg rejected)`
- 5 min: `TestClient.delete() does not accept json kwarg in httpx 0.27`
- 2 min: `to_json() included None fields not matching API output`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
