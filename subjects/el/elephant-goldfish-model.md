# elephant-goldfish-model

**Verdict: runs.** Argusic Score 88 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/google/elephant-goldfish-model, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/elephant-goldfish-model

## Pinned environment

- Project commit: `d651fe86c12dccc5272274e002674fb8eec4c547`
- Test commit: `d651fe86c12dccc5272274e002674fb8eec4c547`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 1.1 to 3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 72 | 1 | 3 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1188ee8a-65cc-476c-a072-021f8b994e3a) |
| 2 | pass with mocks | 92 | 1 | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f87803ab-0660-4589-8a49-5bb0cf8a9e52) |
| 3 | pass | 100 | 1 | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/895b5b5e-9e37-483d-a2e0-d731fde57165) |

## What was observed on a clean machine

Attempt 1:

- 0.2 min: `Astro site build requires Node.js >=22.12.0, container has v18.19.1. No root to upgrade.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
