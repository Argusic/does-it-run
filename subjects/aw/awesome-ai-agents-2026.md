# awesome-ai-agents-2026

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Zijian-Ni/awesome-ai-agents-2026, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/awesome-ai-agents-2026

## Pinned environment

- Project commit: `2829da8c26f44e9a1296904e2d0a3cf73fa9ebfa`
- Test commit: `2829da8c26f44e9a1296904e2d0a3cf73fa9ebfa`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.2 to 2.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 2.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c1aa787a-4f8f-463c-a70c-baaa0b0882e9) |
| 2 | pass | 100 | 0 | 2.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/2d47f728-cb36-459b-b0ad-8e0cbd916357) |

## What was observed on a clean machine

Attempt 2:

- `refresh_repository_status.py requires GitHub CLI (gh) which is not available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
