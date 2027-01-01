# CodeGraphContext

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/CodeGraphContext/CodeGraphContext, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/codegraphcontext

## Pinned environment

- Project commit: `8e08dcc9a0e87d22fc7c373cb571d520a21367ef`
- Test commit: `8e08dcc9a0e87d22fc7c373cb571d520a21367ef`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 28.5 to 65.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 36.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/30f33dbc-150f-413f-b30d-8c015ef7956c) |
| 2 | pass | 100 | 2.5 | 28.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/6576bf07-46ea-429c-bb5a-f5969136b18f) |
| 3 | pass | 100 | 0.5 | 65.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e84f8cd4-c42c-48eb-8040-152818ba2c5b) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `Unit test failures: 2 Haskell parser tests failing due to tree-sitter-haskell grammar drift - the node name was misspelled 'type_synomym' in an older grammar but is now 'type_synonym' in the current grammar, causing the entire classes query`

Attempt 3:

- 3 min: `Haskell parser query used obsolete node type name 'type_synomym' (tree-sitter-haskell grammar fixed the spelling to 'type_synonym')`
- 2 min: `execute_query raised Exception on bad queries, crashing entire file parse instead of logging a warning and returning empty`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
