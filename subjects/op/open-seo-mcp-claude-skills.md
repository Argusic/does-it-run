# open-seo-mcp-claude-skills

**Verdict: could not verify.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/open-seo-mcp-claude-skills

## Pinned environment

- Project commit: `8a417253da24e8378b609f71fd68411e42d7da7f`
- Test commit: `8a417253da24e8378b609f71fd68411e42d7da7f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 3; wall time 0.6 to 2.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 0.1 | 2.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d5d2a7d2-4ede-401f-a297-de3184ae53ac) |
| 2 | fail | 50 | 1 | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/33f13660-83fc-4f3f-80e7-39b7023636eb) |
| 3 | fail | 50 | 0.1 | 0.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/727cd437-9f5d-48f4-813d-4b3ba4f7448e) |

## What was observed on a clean machine

Attempt 1:

- 1.3 min: `Pillow module not pre-installed`
- 0.6 min: `websocket-client module not pre-installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
