# awesome-claude-code-subagents

**Verdict: runs.** Argusic Score 80.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/VoltAgent/awesome-claude-code-subagents, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/awesome-claude-code-subagents

## Pinned environment

- Project commit: `82b73821baa7a911d5b14cfb6da238b7f0db6b42`
- Test commit: `82b73821baa7a911d5b14cfb6da238b7f0db6b42`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services, no run possible
- Valid runs: 3; wall time 2.5 to 4.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 4.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/97cbec47-fd6b-48c1-a00c-3a87a22482ab) |
| 2 | pass with mocks | 92 | 0 | 3.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/72a77c63-ab7e-4592-b8ed-a2fd71bcf40e) |
| 3 | fail | 50 | 1 | 2.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e7a781fa-6967-44a3-b53a-a1786011b2e0) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `Interactive installer install-agents.sh requires a TTY and fails with piped input (exit code 1). Uses set -e and read -p which don't handle non-interactive stdin.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
