# mkdocs

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mkdocs/mkdocs, licensed BSD-2-Clause, written in Python.

Evidence and recordings: https://argusic.com/subject/mkdocs

## Pinned environment

- Project commit: `2862536793b3c67d9d83c33e0dd6d50a791928f8`
- Test commit: `2862536793b3c67d9d83c33e0dd6d50a791928f8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.7 to 7.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 4.4 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/4032bd93-c255-4f50-a6f9-88c26f7d801c) |
| 2 | pass | 100 | 0.5 | 7.7 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1d44d634-da34-4e2a-8b5d-edb719e0fd84) |
| 3 | pass | 100 | 0.3 | 3.7 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/b4f05ab9-0b8c-4895-88f2-20f843d19d57) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `2 test failures in test_draft_docs_with_comments_from_user_guide: PathSpec lines with leading whitespace caused pathspec to produce a no-op pattern set`

Attempt 2:

- 1 min: `PathSpec.run_validation passed splitlines() with leading whitespace to GitIgnoreSpec, causing all patterns to silently fail to match`

Attempt 3:

- 0.1 min: `Python environment is externally managed (PEP 668) - required creating a virtual environment`
- 0.5 min: `Draft_docs config parsing stripped leading whitespace from multiline patterns, causing 2 test failures`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
