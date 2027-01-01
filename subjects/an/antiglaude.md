# antiglaude

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sksarvesh007/antiglaude, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/antiglaude

## Pinned environment

- Project commit: `0b3548cde689080c97a4f7ad5ef7792a81469135`
- Test commit: `0b3548cde689080c97a4f7ad5ef7792a81469135`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 1.4 to 1.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 12 | 1.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/89121481-6179-417d-9336-9d1cff97ca04) |
| 2 | pass | 100 | 0.35 | 1.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a26bcf59-846c-49e0-8866-2fbf2f404937) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Python binary is 'python3' not 'python'`
- 2 min: `uv not in PATH initially`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
