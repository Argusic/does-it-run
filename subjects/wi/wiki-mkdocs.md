# Wiki_MkDocs

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/linyuxuanlin/Wiki_MkDocs, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/wiki-mkdocs

## Pinned environment

- Project commit: `6a41dd3cf1eff364854064fcbaf6dce2ecb73565`
- Test commit: `6a41dd3cf1eff364854064fcbaf6dce2ecb73565`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.8 to 6.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 3.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0898f37e-e3a0-4ed5-9fd9-913f4b2a063c) |
| 2 | pass | 100 | 0.5 | 6.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/997e9a5c-a232-4ecc-ab46-a86a879d0ae5) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `mkdocs build crashed in mkdocs-rss-plugin git_manager/ci.py commit_count() with IndexError: list index out of range because the provisioned repo had zero git refs (detached FETCH_HEAD, no branches/tags), so for_each_ref() returned an empty`

Attempt 2:

- 0.5 min: `pip install blocked by externally-managed-environment (PEP 668)`
- 0.5 min: `mkdocs-rss-plugin crash from shallow git clone (IndexError)`
- `RSS plugin git log warnings for pages not in shallow history`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
