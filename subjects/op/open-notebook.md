# open-notebook

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lfnovo/open-notebook, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/open-notebook

## Pinned environment

- Project commit: `579728c6e7004ca4f328b742340a3331a4404112`
- Test commit: `579728c6e7004ca4f328b742340a3331a4404112`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 5.8 to 5.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 5.8 | 3 | 3 | standard | reviewed on 2027-01-02 | [run](https://argusic.com/run/df3ef907-5b04-4696-bb5b-8e705c85f9fe) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js 18.x installed, project requires >=22.12.0`
- 1 min: `uv not installed in the environment`
- 1 min: `pip install uv failed due to PEP 668 (externally-managed-environment)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
