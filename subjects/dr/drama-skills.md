# drama-skills

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zenstory-ai/drama-skills, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/drama-skills

## Pinned environment

- Project commit: `8cf7404981b7095b498e061832bb3c9ffd6a42be`
- Test commit: `8cf7404981b7095b498e061832bb3c9ffd6a42be`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.5 to 14.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 14.8 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/5c849e6b-db8e-4136-bdb0-d6dd61547b68) |
| 2 | pass | 100 | 6 | 11.8 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/7588537d-7720-4005-ac7a-02ed65d27af7) |
| 3 | pass | 100 | 0 | 6.5 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/b022b351-816c-476c-8544-dc4a18ff01a2) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `ruff not found in PATH , installed via pip3 --break-system-packages`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
