# devrescue

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/brunnojob/devrescue, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/devrescue

## Pinned environment

- Project commit: `57ad22588211cd3bb60c18e7fbdd70ab9bb7337d`
- Test commit: `57ad22588211cd3bb60c18e7fbdd70ab9bb7337d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.5 to 3.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 3.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3116aab4-8292-48fe-9926-244b6d10abdc) |
| 2 | pass | 100 | 45 | 3.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c8855ae6-0594-447e-a1cb-f19354b109e9) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `npm's optional-dependencies bug caused @rolldown/binding-linux-x64-gnu to not be installed, breaking rolldown/vitest/vite. Error: Cannot find native binding.`

Attempt 2:

- 5 min: `Node.js v18.19.1 installed but project requires >=22`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
