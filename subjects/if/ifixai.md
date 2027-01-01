# iFixAi

**Verdict: runs.** Argusic Score 91.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ifixai-ai/iFixAi, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/ifixai

## Pinned environment

- Project commit: `a97869975ff7d3c65558060fbb926efe6c0da452`
- Test commit: `a97869975ff7d3c65558060fbb926efe6c0da452`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 2.7 to 8.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 2.9 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/3eb61ce7-8ea4-4b47-8346-b7880ad6b00b) |
| 2 | pass with mocks | 92 | 1.5 | 2.7 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/65741ebc-15d7-4cad-b0bc-e0c5a7594dc2) |
| 3 | pass with mocks | 82 | 0.77 | 8.2 | 4 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a94f4c5f-efc0-4bc4-a9a0-3349cd3cb958) |

## What was observed on a clean machine

Attempt 3:

- 8 min: `The documented mock smoke path exited 2 and emitted a telemetry notice despite promising a no-network plumbing check; omitting --model mock also made V05 pass instead of the documented INCONCLUSIVE result.`
- 1 min: `python -m pytest -q exited 5 and reported 'no tests ran' because the repository contains no test suite.`
- 4 min: `The generated summary labelled the self-judged run 'Evaluation Mode: single', while the CLI reported self and report metadata had self_judged=true.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
