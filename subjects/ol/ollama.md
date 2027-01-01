# ollama

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ollama/ollama, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/ollama

## Pinned environment

- Project commit: `41fe6e017997178532a0ff4420bdc93f1cf95f7f`
- Test commit: `41fe6e017997178532a0ff4420bdc93f1cf95f7f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 9.6 to 9.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 9.5 | 9.6 | 2 | 2 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/b1530354-69b9-444e-be30-c9d417d227d7) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `Go (golang) not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
