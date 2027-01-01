# serenity-skill

**Verdict: runs.** Argusic Score 76.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/muxuuu/serenity-skill, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/serenity-skill

## Pinned environment

- Project commit: `7175becb67cccdeae1ae03cbb8428fe1954b892d`
- Test commit: `7175becb67cccdeae1ae03cbb8428fe1954b892d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 1.1 to 4.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 3 | 4.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/78090412-62e2-4c0c-ad60-9095d2718c8c) |
| 2 | pass | 100 | 2 | 2.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/33024260-fba6-48d6-aa36-0cf93203162a) |
| 3 | fail | 80 | 0.5 | 1.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5c389102-d5d2-460c-9ede-4de629e309d5) |

## What was observed on a clean machine

Attempt 3:

- 0.5 min: `Validator requires the parent directory to be named 'serenity-skill', but the repo was cloned into a directory called 'repo'. This is expected when cloning outside the skill install path.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
