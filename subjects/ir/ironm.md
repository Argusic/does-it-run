# ironm

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/thetahealth/ironm, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/ironm

## Pinned environment

- Project commit: `c509bb24ed61c62df5ceb26d9f9cb41b74808b50`
- Test commit: `c509bb24ed61c62df5ceb26d9f9cb41b74808b50`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.2 to 5.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 22 | 5.1 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/e6e62186-8b2e-408e-b7a5-d73bb5cb4e2e) |
| 2 | pass | 100 | 3 | 4.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/fea1eb96-a2a1-4a9d-8de1-1efae28c6afd) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `git-lfs not installed in system , LFS data files were git-lfs pointers`
- 1 min: `No uv binary available for dependency management`
- 2 min: `System Python is 3.12, project requires >=3.13`
- 2 min: `micromamba not available for PostgreSQL deployment`
- 6 min: `PostgreSQL 18 + pgvector not installed`

Attempt 2:

- `Image download failed: quad-stretch-1.png returned HTTPError (1 of 300 images)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
