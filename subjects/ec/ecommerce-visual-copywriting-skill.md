# ecommerce-visual-copywriting-skill

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/feichanggege/ecommerce-visual-copywriting-skill, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/ecommerce-visual-copywriting-skill

## Pinned environment

- Project commit: `4a5a6396cd54709a203a82065801f64d5cb7286e`
- Test commit: `4a5a6396cd54709a203a82065801f64d5cb7286e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.6 to 10.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 11 | 10.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/747d0821-6e03-4111-8910-25970e0ccfd7) |
| 2 | pass | 100 | 4 | 1.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a1d4b544-7fe3-4440-8bdd-b9b93cba74e4) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `README install 'npx skills add feichanggege/ecommerce-visual-copywriting-skill' crashed on Node v18: skills@1.7.2 requires node >=22.20 and failed on node:util/styleText`
- 3 min: `tools/verify-skill.py FAIL: SKILL.en.md missing expected text: Evidence ledger`

Attempt 2:

- 1 min: `SKILL.en.md missing expected text: Evidence ledger`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
